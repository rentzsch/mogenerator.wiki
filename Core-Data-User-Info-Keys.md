Mogenerator uses the Core Data model's User Info key-value pairs to apply special behavior to specific entities and attributes.  You can find these key-value pairs in the Data Model Inspector when editing a Core Data model.  An example:

![](https://raw.githubusercontent.com/alexdunn/storage/master/mogenerator_key_value_example.png)

## Entity Key-Value Pairs
| Key                              | Description | Values           |
| -------------------------------- | -------------------------- | :----------------:|
| `mogenerator.customBaseClass`    | By default, classes are generated as subclasses of `NSManagedObject`.  Set this key to have your Core Data entity's superclass set to your specified class.       | The name of your class, such as `MyCustomNSManagedObject`        |

## Attribute Key-Value Pairs
| Key                         | Description                 | Values           |
| --------------------------- |:---------------------------:| --------------------------- |
| `mogenerator.readonly`      | Make this generated `@property` `readonly` | `YES`, `NO`       |

### Note
There may be more valid key-value pairs that aren't documented here.  
