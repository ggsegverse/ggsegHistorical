# Changelog

## ggsegHistorical 2.0.1

- The package describes itself as part of the ggsegverse

## ggsegHistorical 2.0.0

- `brodmann`, `campbell`, `economo`, `flechsig`, `kleist` and `smith`
  are rebuilt with the current ggseg.extra pipeline as S7 `ggseg_atlas`
  objects; `region` now follows the label/region/display contract
  (`BA1_3` becomes `ba1 3`) and `display` keeps the source spelling.
  Requires ggseg.formats \>= 0.0.4.9073.
