		User
-------------------------------------
-firstName:		String
-lastName:		String
-uesrName:		String
-password:		String
-email:			String
-securityQuestion:	String
-secutityAnswer:	String
-------------------------------------
 User()
 User(firstName:String,lastName:String,
	userName:String,password:String,
	email:String,
	securityQuestion:String,
	securityAnswer:String)
#getPassword():String
#bookFlight():void
#removeFlight(?flight?):void
#getFlight(?):ArrayList<String>

***********************************

		Customer
-----------------------------------
-address:	String
-state:		String
-zip:		int
-SSN:		int
-----------------------------------
 Customer()
 Customer(firstName:String,lastName:String,
	userName:String,password:String,
	email:String,
	securityQuestion:String,
	securityAnswer:String,
        address:String,state:String,
        zip:int,SSN:int)

********************************************

		Admin
--------------------------------------
--------------------------------------
 Admin()
 Admin(firstName:String,lastName:String,
	userName:String,password:String,
	email:String,
	securityQuestion:String,
	securityAnswer:String)
 addFlight():void
 updateFlight():void
 deleteFlight():void