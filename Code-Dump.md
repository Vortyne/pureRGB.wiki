```DEF MAX_LEARNSET_LENGTH EQUS 27

GetLearnsetPointerInHL:
	ld hl, EvosMovesPointerTable
	ld a, [wPokedexNum] ; TODO: need to convert to pokemon ID?
	ld b, 0
	ld c, a
	add hl, bc
	add hl, bc
	ret

; Loads level up learnset into wram, 2 bytes for each move, 1st one = level it's learned, 2nd one = which move
; due to the size of wram space, max learnset length will be 27 moves. Should be sufficient.
LoadLevelUpLearnsetIntoWRAM:
	call GetLearnsetPointerInHL
	; skip to learnset
.loopSkipEvos
	ld a, [hli]
	and a
	jr nz, .loopSkipEvos
	push hl
	; fall through
LoadLearnsetData:
	ld c, 0
.getLengthLoop
	ld a, [hli]
	and a
	jr z, .doneGetLength
	inc hl
	inc c
	jr .getLengthLoop
.doneGetLength
	; b is still 0 from earlier
	pop hl
	ld a, c
	cp MAX_LEARNSET_LENGTH x 2 + 1
	ret z ; don't copy anything if the learnset is too long
	ld [wDexMaxSeenMon], a
	ld de, wLearnsetList ; TODO: declare label at wItemList
	rst _CopyData
	; TODO: end byte = 0?
	ret
	
LoadEvosIntoWram:
	call GetLearnsetPointerInHL
	jr LoadLearnsetData
	
; Load TM Learnset into wram, 1 byte per move that is learnable, byte value = TM/HM item ID
; TODO: into tms.asm
LoadTMLearnsetIntoWram:
	ld a, [wPokedexNum] ; TODO: need to convert to pokemon ID?
	push af
	ld [wCurSpecies], a
	call GetMonHeader
	ld de, wLearnsetList - 1
	ld hl, TechnicalMachines
	ld b, 0
.loop
	inc de
	; load total length of TMs+HMs
	ld a, [hli]
	ld [wMoveNum], a
	push hl
	push bc
	push de
	call CanLearnTMBody
	ld a, c
	pop de
	pop bc
	pop hl
	and a
	jr z, .notLearnable
	ld a, b
	add $C4 ; TM item ID offset
	ld [de], a
.notLearnable
	inc b
	ld a, b
	cp NUM_HMS + NUM_TMS + 1
	assert (NUM_HMS + NUM_TMS) < 56
	jr nz .loop
        dec a
	ld [wDexMaxSeenMon], a
	xor a
	ld [de], a ; end list with a 0
	pop af
	ld [wPokedexNum], a ; TODO: need to convert to pokemon ID?
	ret
```

```
ShowMonLearnset:
	ld a, [wListScrollOffset]
	push af
	ld a, [wCurrentMenuItem]
	push af
.learnsetList
	ld hl, wTopMenuItemY
	ld a, 3
	ld [hli], a ; top menu item Y
	xor a
	ld [hli], a ; top menu item X
	inc a
	ld [wMenuWatchMovingOutOfBounds], a
	inc hl
	inc hl
	ld a, 6
	ld [hli], a ; max menu item ID
	ld [hl], D_LEFT | D_RIGHT | B_BUTTON | A_BUTTON
	call ShowLevelUpLearnset
	jr c, .showMovedex
	cp 1
	
	
.exitLearnset
	pop af
	ld [wCurrentMenuItem], a
	pop af
	ld [wListScrollOffset], a
	ret
.showMovedex
	ret
	
LearnsetViewJumpTable:
	dw ShowLevelUpLearnset
	dw ShowTMLearnset
	dw ShowEvolutions
	
PrepLearnsetList:
	xor a
	ldh [hAutoBGTransferEnabled], a
	hlcoord 4, 2
	lb bc, 14, 10
	call ClearScreenArea
	hlcoord 1, 3
	ld a, [wListScrollOffset]
	ld [wLearnsetIndex], a
	ld d, 7
	ld a, [wDexMaxSeenMon]
	cp 7
	ret nc
	ld d, a
	dec a
	ld [wMaxMenuItem], a
	ret
	
	
ShowLevelUpLearnset:
	callfar LoadLevelUpLearnsetIntoWRAM
.loop
	call PrepLearnsetList
.printMoveEntryLoop
	ld a, [wLearnsetIndex]
	inc a
	ld [wLearnsetIndex], a
	push af
	push de
	push hl
;;;; page specific code starts
	ld de, LvText
	call PlaceString ; Place "Lv" text
	push hl
	; get level the move is learned at into e
	ld hl, wLearnsetList
	ld d, 0
	dec a
	ld e, a
	add hl, de
	add hl, de
	ld a, [hl]
	ld e, a
	pop hl
	lb bc, LEADING_ZEROES | 1, 3
	call PrintNumber ; print level
;;;; page specific code ends
	push hl
	ld a, [wPokedexNum]
	push af
	ld a, [wLearnsetIndex]
	ld hl, wLearnsetList
	ld d, 0
	ld e, a
	add hl, de
	add hl, de
	inc hl
	ld a, [hl]
    ld [wMoveDexMoveID], a
	ld hl, wMoveDexSeen
	call IsMoveBitSet
	jr nz, .getMoveName ; if the player has seen the pokemon
	ld de, .dashedLine ; print a dashed line in place of the name if the player hasn't seen the pokemon ; TODO: reuse dashed lines
	jr .skipGettingName
.dashedLine ; for unseen pokemon in the list
	db "----------@"
.getMoveName
	call GetMoveName
.skipGettingName
	pop af
	ld [wPokedexNum], a
	pop hl
	inc hl ; add a space before the move name is printed
	call PlaceString
	pop hl
	ld bc, 2 * SCREEN_WIDTH
	add hl, bc
	pop de
	pop af
	ld [wLearnsetIndex], a
	dec d
	jr nz, .printMoveEntryLoop
	ld a, 01
	ldh [hAutoBGTransferEnabled], a
	call Delay3
	call GBPalNormal
	call HandleMenuInput
	bit BIT_B_BUTTON, a
	jp nz, .buttonBPressed
	bit BIT_A_BUTTON, a 
	jp nz, .buttonAPressed
.checkIfUpPressed
	bit BIT_D_UP, a
	jr z, .checkIfDownPressed
.upPressed ; scroll up one row
	ld a, [wListScrollOffset]
	and a
	jp z, .loop
	dec a
	ld [wListScrollOffset], a
	jp .loop
.checkIfDownPressed
	bit BIT_D_DOWN, a
	jr z, .checkIfRightPressed
.downPressed ; scroll down one row
	ld a, [wDexMaxSeenMon]
	cp 7
	jp c, .loop ; can't if the list is shorter than 7
	sub 7
	ld b, a
	ld a, [wListScrollOffset]
	cp b
	jp z, .loop
	inc a
	ld [wListScrollOffset], a
	jp .loop
.checkIfRightPressed
	bit BIT_D_RIGHT, a
	jr z, .checkIfLeftPressed
.rightPressed 
	ld a, 1 ; go to right data view
	and a
	ret
.checkIfLeftPressed
	bit BIT_D_LEFT, a
	jr z, .buttonAPressed
.leftPressed
	ld a, 2 ; go to left data view
	and a
	ret
.buttonAPressed
	xor a
	scf
	ret
.buttonBPressed
	xor a
	and a
	ret

LvText:
	db "Lv@"

TMLearnsetListPrint:
	push hl
	; get the item ID into 
	ld hl, wLearnsetList
	ld d, 0
	dec a
	ld e, a
	add hl, de
	ld a, [hl]
	ld e, a
	pop hl
	lb bc, LEADING_ZEROES | 1, 3
	jp PrintNumber ; print level
```
