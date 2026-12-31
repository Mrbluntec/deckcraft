# Parche MOGA de accesskit_consumer 0.39.3

Origen: crate publicada en crates.io (`accesskit_consumer` 0.39.3, MIT OR Apache-2.0,
repositorio https://github.com/AccessKit/accesskit). Se conserva tal cual salvo el
cambio siguiente, hecho para el fork MOGA de DeckCraft
(storytold/deckcraft#3352: "Editor freezes on certain empty text fragments due to an
infinite loop in AccessKit").

## Cambio

`src/text.rs`, `Position::backward_to_line_start`: se quita el `biased_to_start` que
seguía a `line_start()`.

Cuando una línea empieza con un text run vacío, `line_start()` devuelve ese run vacío
en el índice 0; `biased_to_start` lo saltaba al run siguiente en el índice 0 —la
posición de partida—, así que `backward_to_line_start()` devolvía el mismo punto y
`backward_to_paragraph_start()` (que repite el paso hasta llegar a un principio de
párrafo) no terminaba nunca.

## Prueba

`src/text.rs`, `backward_to_line_start_moves_off_an_empty_run_at_the_line_start`:
falla sin el cambio (el paso devuelve la misma posición) y pasa con él.
`cargo test --lib` en esta crate: 218 pruebas en verde.
