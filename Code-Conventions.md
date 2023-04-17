### Code Naming Conventions

Naming conventions should be treated as law. A project that conforms to a naming convention is able to have its assets managed, searched, parsed, and maintained with incredible ease.

## Variables

**case**
<br>public = PascalCase
<br>private = _camelCase
<br>[SerializeField] private = camelCase

One Exception is UnityEvents which use camelCase and start with 'on'

# Naming examples:

```csharp
namespace FeatureName
{
	/// <summary>  
	/// Brief summary of what the class does
	/// </summary>
    public class Account
    {
      [Tooltip("Public variables set in the Inspector, should have a Tooltip only if the variable is unclear to what it is")]
      public static string BankName;
      
      //Static decimals should have a description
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
        // ...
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


_Source: [USB by Bob Hoogenboom](https://bobbymakesgames.gitbook.io/unity-style-guide-and-code-conventions/~/changes/JHSQdPXfNVtOWaDX3vKP/)_