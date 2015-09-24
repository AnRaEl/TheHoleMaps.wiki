## GameType (поле gameType)
* Classic = 1,
* GhostFigure = 2,
* RotationLimit = 5,
* ClassicBoss = 9

## LevelType (поле Type)
* Regular = 0,
* Node = 1, // не используется
* Boss = 2

## ClassicGameModeType (classicGameType)
должен быть 0

## FigureBlockType
* Cube = 0,
* Octahedron = 1,
* Icosahedron = 2,
* Dodecahedron = 3,
* Capsule = 4,
* Tetrahedron = 5,
* Bar = 6

## BlockRotationType
* NormalRotation = 0,
* Random = 1

## FigureRotationType
игнорируется

## SuccessCheckOption
* Perfect = 0,
* AtLeastOneBlock = 1,
* EachHoleMinPercent = 2,
* TotalBlocksMinPercent = 3

## RewardCreditType (поле creditType)
* None = 0,
* PerTotalSuccessfulBlocks = 1,
* Fixed = 2,
* Custom = 3