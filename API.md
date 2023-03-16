The backend is written in Nodejs with Express
The database is MongoDB

### Models:
#### User
    Id: String
    Firstname: String
    Lastname: String
    Email: String
    Password: String
    Sport: Sport
    SkiLevel: Level
    SnowboardLevel: Level
    Reviews: Array of Reviews

#### Mountain
    id: String
    name: String
    numLifts: Number
    trails: Array of Strings
    locationTown: String
    locationState: State
    websiteURL: String

#### Trail
    id: String
    name: String
    mountain: String (mountain id)
    trailLevel: TrailLevel
    difficulty: TrailDifficulty
    rating: Number
    mountainMapURL: String

#### Review
    id: String
    user: String (user id)
    entity: String (mountain or trail id)
    rating: Number
    trailDifficulty: Number
    note: String
    reviewType: ReviewType

### Enums:
    Sport - Ski, Snowboard, Both
    Level - Beginner, Intermediate, Expert, NA
    ReviewType - Mountain, Trail
    State - All US States
    TrailLevel - Green, Blue, Black, Double Black
    TrailDifficulty - Easy, Medium, Hard