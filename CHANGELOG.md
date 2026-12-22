## v0.1.0

* First release.

## v0.2.0

* Support FNT V0 (Higurashi no Naku Koro ni Matsuri - Kakera Asobi).

## v0.2.1

* Fix FNT V0 glyph header bit layout (separate 5-bit `y_offset` from bit-19 `is_compressed` flag).
* Clamp FNT V0 glyph `y_offset + height` to 30 rows (390-byte buffer limit) to prevent `memset` underflow in PS2 games.
