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
