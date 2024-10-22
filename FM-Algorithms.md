Output operators are coloured blue. Operator 1 can also feedback into itself (see CC 15).

| Algorithm | Operator Arrangement                |
| --------- | ----------------------------------- |
| 0         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/0.svg?sanitize=true" /> |
| 1         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/1.svg?sanitize=true" /> |
| 2         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/2.svg?sanitize=true" /> |
| 3         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/3.svg?sanitize=true" /> |
| 4         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/4.svg?sanitize=true" /> |
| 5         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/5.svg?sanitize=true" /> |
| 6         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/6.svg?sanitize=true" /> |
| 7         | <img src="https://raw.githubusercontent.com/rhargreaves/mega-drive-midi-interface/master/docs/algorithms/7.svg?sanitize=true" /> |

### Algorithm shape confusion

Documentation on the YM2612 frequently muddles the second and third operators of algorithms 0-4 and 6. This is likely due to SEGA documentation (the Genesis Sound System Manual) incorrectly labelling the operators, as accessed via their respective registers, in sequential order, rather than 1st, 3rd, 2nd, 4th which is how the registers are ordered. This project abstracts away the odd register ordering internally and exposes the more logical algorithm shapes externally.

After all, it makes far more sense to have algorithm 0 route operators 1 -> 2 -> 3 -> 4 rather than 1 -> 3 -> 2 -> 4 doesn't it?