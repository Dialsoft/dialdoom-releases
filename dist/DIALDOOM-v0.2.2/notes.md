
> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALDOOM now places the cursor again before a line gets
  that long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.

Nothing else has changed. Players, scores and your settings stay as they
are.

