Just a proposal at this stage - please add/move as you see fit.
Note slot indicator bars can't span across rows 8/9, 16/17.  That would complicate the coding and make them slower.

```Screen is 32x24 chars
    | 12345678901234567890123456789012 |
    | -------------------------------- |
    | Time XXXXX          Score XXXXXX | 1
    |                                  | 2
    |                  Order Queue     | 3
    | Slot 1 W         Cheese melt     | 4
    | XXXXXXXX         Brown toast     | 5
    | XXXXXXXX         baGel           | 6
    |                  White toast     | 7
    |                                  | 8
    | Slot 2 G                         | 9
    | XXXXXXXX                         | 10
    | XXXXXXXX                         | 11
    |                  Commands        | 12
    |                  Brown Bread     | 13
    | Slot 3 C         Slot 4          | 14
    | XXXXXXXX         Toast it!       | 15
    | XXXXXXXX         Slot 2          | 16
    |                  Pop it!         | 17
    |                                  | 18
    | Slot 4                           | 19
    | XXXXXXXX                         | 20
    | XXXXXXXX                         | 21
    |                                  | 22
    |                                  | 23
    |                                  | 24
    | -------------------------------  |
```