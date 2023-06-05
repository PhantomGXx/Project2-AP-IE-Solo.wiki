__Welcome to the Project2-AP-IE- Github wiki!__


_Written by ASN (401104179)_

# ShopAndSellNow ©  - International Online Shop 
## Introduction


***

### Building Class
The Building class, which is our **main** class, has six main attributes defined in its constructor: **Name**, **Building**, **Owner**, **Usage**, **Address**, **Age**, and **Worth**. Name, Building, Owner, and Address are _strings_, while Age and Worth are _integers_. The class has four instance methods:

* Description(): returns a string that describes the Building's attributes.

`return f"{self.Name} {self.Building} is owned by {self.Owner} and used as a(n) {self.Usage} building by the address {self._Address}, built {self.Age} years ago and worth {self.Worth} dollars."`

* Enter(x): Returns a message when someone enters the building.

* Exit(x): Returns a message when someone exits the building.

* Sell(x) and Buy(x): Return messages when the Building is bought or sold.



***


### **Inheritance Example:** Apartment( )
The Apartment class is derived from the Building class and inherits all its attributes and methods. Additionally, the Apartment class has several new attributes defined in its constructor: 

* _NumberOfLevels_

* _NumberOfApartments_

* _NumberOfResidents_

* _CaretakerName_

* _MonthlyPayment_


This class defines several instance methods that simulate activities that might occur in an apartment building, such as:

* Payment(x): Simulates a resident making their monthly rent payment.

* Advertisement(): Returns a message advertising the apartment building to potential renters.

`return f"{self.Name} {self.Building} has {self.NumberOfLevels} levels with {self.NumberOfApartments} homes inside. Each home is worth {(self.Worth / self.NumberOfApartments)} dollars. Join the neighborhood today!"`

* CallCaretaker(x): Simulates a resident calling the building caretaker.

* Sleep(x): Simulates a resident going to sleep in their apartment.

* Partying(x): Simulates a resident throwing a party in their apartment.

* Report(x): Simulates a resident reporting noise from another apartment.


***


### **Encapsulation Example:** Bank( )
The Bank class is derived from the Building class and inherits all its attributes and methods. Additionally, like the Apartment class, the Bank class has several new attributes defined in its constructor: 

*	_NumberOfSafes_ (Private Member)

* 	_NumberOfEmployees_ 

*	_NumberOfGuards_

Encapsulation is a concept in object-oriented programming that involves protecting the data within an object by controlling access to it. In the Bank class, we can use encapsulation to protect the "NumberOfSafes" attribute, which is a sensitive piece of data that we don't want to be modified or accessed directly from outside the class. To achieve this, we can make "NumberOfSafes" a private member of the class by adding double underscores before the variable name, as shown below:

`self.__NumberOfSafes`





