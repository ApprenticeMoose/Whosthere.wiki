Welcome to the Whosthere wiki!
```swift
final class Athlete: NSManagedObject, Identifiable, Codable {
    enum CodingKeys: CodingKey {
        case identifier, name, dateCreated, isFavourite, dob, team, athleteLevelUp, athletesLevelDown
    }
    
    @NSManaged var identifier: UUID

```
hier ist die codeGen ultra nice
