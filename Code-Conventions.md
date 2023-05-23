### Code Naming Conventions

Naming conventions should be treated as law. A project that conforms to a naming convention is able to have its assets managed, searched, parsed, and maintained with incredible ease.

# Naming examples:

## Variables

**case**
<br>public = PascalCase
<br>private = _camelCase
<br>[SerializeField] private = camelCase
<br>UnityEvents = [on]PascalCase

## Class Organization

Classes should be organized with the reader in mind rather than the writer. Since most readers will be using the public interface of the class
Source files should contain only one public type, although multiple internal classes are allowed.
Source files should be given the name of the public class in the file.
Organize namespaces with a clearly defined structure,
Class members should be alphabetized, and grouped into sections:
* Constant Fields.
* Static Fields.
* Fields.
* Constructors.
* Properties.
* Events / Delegates.
* LifeCycle Methods (Awake, OnEnable, OnDisable, OnDestroy).
* Public Methods.
* Private Methods.
* Nested types.
Within each of these groups order by access:
* public.
* serializedFields.
* internal.
* protected.
* private.

The only exception is serialized or public UnityEvent which should always be declared under everything else. this is to make the inspector more organized.

```csharp
     namespace ProjectName
     {	
	     /// <summary>  
	     /// Brief summary of what the class does
	     /// </summary>
    	public class Account
    	{
     	 [Tooltip("Public variables set in the Inspector, should have a Tooltip")]
     	 public static string BankName;
      
		  /// <summary>  
		  /// They should also have a summary
		  /// </summary>
    	 public static decimal Reserves;
 
     	 public string BankName;
     	 public const string ShippingType = "DropShip";
      
     	 private float _timeToDie;
      
     	 // UnityEvents should always be defined last. this is to make the editor look more readable.
    	 public UnityEvent onOpened = new();
     	 public UnityEvent onClosed = new();
	 
    	 public string Number {get; set;}
    	 public DateTime DateOpened {get; set;}
     	 public DateTime DateClosed {get; set;}
     	 public decimal Balance {get; set;}
            
     	 public Awake()
     	 {
     	   //...

     	 }
      
     	 #endregion
		  #region Public Methods
	  
    	  public AddObjectToBank()
    	  {
    	    // ...
    	  }
   	  }
	}
```

## Scripting Templates

To save some time you can overwrite Unity's default script template with your own to automatically setup the namespace and regions etc. See this Unity  article to learn how.

## Namespace

Use a namespace to ensure your scoping of classes/enum/interface/etc won't conflict with existing ones from other namespaces or the global namespace. The project should at minimum use the projects name for the Namespace to prevent conflicts with any imported Third Party assets.
All Public Functions Should Have A Summary
Simply, any function that has an access modifier of Public should have its summary filled out.

```csharp
    public void Fire()
    {
      // Fire the gun.
    }
```

## Commenting

Comments should be used to describe intention, algorithmic overview, and/or logical flow. It would be ideal if from reading the comments alone someone other than the author could understand a function’s intended behavior and general operation.
While there are no minimum comment requirements and certainly some very small routines need no commenting at all, it is hoped that most routines will have comments reflecting the programmer’s intent and approach.

## Comment style

Place the comment on a separate line, not at the end of a line of code.
Begin comment text with an uppercase letter.
End comment text with a period.
Insert one space between the comment delimiter (//) and the comment text, as shown in the following example.
The // (two slashes) style of comment tags should be used in most situations. Where ever possible, place comments above the code instead of beside it. Here are some examples:

```csharp
     // Sample comment above a variable.
     private int _myInt = 5;
```

## Spacing

Do use a single space after a comma between function arguments.
Example: Console.In.Read(myChar, 0, 1);
* Do not use a space after the parenthesis and function arguments.
* Do not use spaces between a function name and parenthesis.
* Do not use spaces inside brackets.

## Naming Conventions

Naming conventions should be treated as law. A project that conforms to a naming convention is able to have its assets managed, searched, parsed, and maintained with incredible ease.

## Compiling
All scripts should compile with the least amount of warnings possible and zero errors. You should fix script warnings and errors immediately as they can quickly cascade into very scary unexpected behavior.
Do not submit broken scripts to source control. If you must store them on source control, shelve/stash them instead.

## Functions

This section describes how you should author functions, events, and event dispatchers. Everything that applies to functions also applies to events, unless otherwise noted.

## Function Naming

The naming of functions, events, and event dispatchers is critically important. Based on the name alone, certain assumptions can be made about functions. For example:
* Is it a pure function?
* Is it fetching state information?
* Is it a handler?
* What is its purpose?
These questions and more can all be answered when functions are named appropriately.
All Functions Should Be Verbs All functions and events perform some form of action, whether its getting info, calculating data, or causing something to explode. Therefore, all functions should start with verbs. They should be worded in the present tense whenever possible. They should also have some context as to what they are doing.

### Good examples:
* Fire - Good example if in a Character / Weapon class, as it has context. Bad if in a Barrel / Grass / any ambiguous class.
* Jump - Good example if in a Character class, otherwise, needs context.
* Explode
* ReceiveMessage
* SortPlayerArray
* GetArmOffset
* GetCoordinates
* UpdateTransforms
* EnableBigHeadMode
* IsEnemy - "Is" is a verb.

### Bad examples:
* Dead - Is Dead? Will deaden?
* Rock
* ProcessData - Ambiguous, these words mean nothing.
* PlayerState - Nouns are ambiguous.
* Color - Verb with no context, or ambiguous noun.

## Functions Returning Bool Should Ask Questions

When writing a function that does not change the state of or modify any object and is purely for getting information, state, or computing a yes/no value, it should ask a question. This should also follow the verb rule.
This is extremely important as if a question is not asked, it may be assumed that the function performs an action and is returning whether that action succeeded.

### Good examples:
* IsDead
* IsOnFire
* IsAlive
* IsSpeaking
* IsHavingAnExistentialCrisis
* IsVisible
* HasWeapon - "Has" is a verb.
* WasCharging - "Was" is past-tense of "be". Use "was" when referring to 'previous frame' or 'previous state'.
* CanReload - "Can" is a verb.

### Bad examples:

* Fire - Is on fire? Will fire? Do fire?
* OnFire - Can be confused with event dispatcher for firing.
* Dead - Is dead? Will deaden?
* Visibility - Is visible? Set visibility? A description of flying conditions?
* Event Handlers and Dispatchers Should Start With On
* Any function that handles an event or dispatches an event should start with On and continue to follow the verb rule.
* Good examples:
* OnDeath - Common collocation in games
* OnPickup
* OnReceiveMessage
* OnMessageRecieved
* OnTargetChanged
* OnClick
* OnLeave Bad examples:
* OnData
* OnTarget

## Variables
The words variable and property may be used interchangeably.

## Variable Naming

### Nouns
All non-boolean variable names must be clear, unambiguous, and descriptive nouns.
case
All variables use PascalCase unless marked as private which use camelCase.
Use PascalCase for abbreviations of 4 characters or more (3 chars are both uppercase).

### Considered Context
All variable names must not be redundant with their context as all variable references in the class will always have context.

### Considered Context Examples:
Consider a Class called PlayerCharacter.

### Bad
* PlayerScore
* PlayerKills
* MyTargetPlayer
* MyCharacterName
* CharacterSkills
* ChosenCharacterSkin
All of these variables are named redundantly. It is implied that the variable is representative of the PlayerCharacter it belongs to because it is PlayerCharacter that is defining these variables.

* Good
* Score
* Kills
* TargetPlayer
* Name
* Skills
* Skin

### Variable Access Level
In C#, variables have a concept of access level. Public means any code outside the class can access the variable. Protected means only the class and any child classes can access this variable internally. Private means only this class and no child classes can access this variable. Variables should only be made public if necessary.
Prefer to use the attribute [SerializeField] instead of making a variable public.
Local Variables Local variables should use camelCase.

### Implicitly Typed Local Variables
Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.

```csharp
  var var1 = "This is clearly a string.";
  var var2 = 27;
  var var3 = Convert.ToInt32(Console.ReadLine());
  // Also used in for loops
  for (var i = 0; i < bountyHunterFleets.Length; ++i) {};
``` 

Do not use var when the type is not apparent from the right side of the assignment. Example:

```csharp
     int var4 = ExampleClass.ResultSoFar();
```

Private Variables Private variables should have a prefix with a underscore _myVariable and use camelCase.

Unless it is known that a variable should only be accessed within the class it is defined and never a child class, do not mark variables as private. Until variables are able to be marked protected, reserve private for when you absolutely know you want to restrict child class usage.

### Do Not use Hungarian notation
Do not use Hungarian notation or any other type identification in identifiers

```csharp
    // Correct
    int counter;
    string name;

    // Avoid
    int iCounter;
    string strName;
```

## Variables accessible in the Editor

### Tooltips
All  variables should have a description in their [Tooltip] fields that explains how changing this value affects the behavior of the script.

### Variable Slider And Value Ranges
All  variables should make use of slider and value ranges if there is ever a value that a variable should not be set to.
Example: A script that generates fence posts might have an editable variable named PostsCount and a value of -1 would not make any sense. Use the range fields [Range(min, max)] to mark 0 as a minimum.
If an editable variable is used in a Construction Script, it should have a reasonable Slider Range defined so that someone can not accidentally assign it a large value that could crash the editor.
A Value Range only needs to be defined if the bounds of a value are known. While a Slider Range prevents accidental large number inputs, an undefined Value Range allows a user to specify a value outside the Slider Range that may be considered 'dangerous' but still valid.

## Variable Types

### Booleans

### Boolean Prefix
All booleans should be named in PascalCase but prefixed with a verb.
Example: Use isDead and hasItem, not Dead and Item.

### Boolean Names
All booleans should be named as descriptive adjectives when possible if representing general information.
Try to not use verbs such as isRunning. Verbs tend to lead to complex states.

### Boolean Complex States
Do not use booleans to represent complex and/or dependent states. This makes state adding and removing complex and no longer easily readable. Use an enumeration instead.

Example: When defining a weapon, do not use isReloading and isEquipping if a weapon can't be both reloading and equipping. Define an enumeration named WeaponState and use a variable with this type named WeaponState instead. This makes it far easier to add new states to weapons.
Enums Enums use PascalCase and use singular names for enums and their values. Exception: bit field enums should be plural. Enums can be placed outside the class space to provide global access.

Example:

```csharp
   public enum WeaponType
   {
     Knife,
     Gun
   }

   // Enum can have multiple values
   [Flags]
   public enum Dockings
   {
     None = 0,
     Top = 1,
   }

   public WeaponType Weapon 
```

## Arrays
Arrays follow the same naming rules as above, but should be named as a plural noun.
Example: Use `Targets`, `Hats`, and `EnemyPlayers`, not `TargetList`, `HatArray`, `EnemyPlayerArray`.

## Interfaces
Interfaces are led with a capital I then followed with PascalCase.
Example: `public interface ICanEat { }`

## Third Party Code
### Changing third party code
When you modify third party document the changes you made in the summery and explain why the changes were necessary.


_Source: [USB by Bob Hoogenboom](https://bobbymakesgames.gitbook.io/unity-style-guide-and-code-conventions/~/changes/JHSQdPXfNVtOWaDX3vKP/)_