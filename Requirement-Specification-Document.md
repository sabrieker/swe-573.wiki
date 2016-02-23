##Software Requirement Specification Document of 
##Web Portal (Boğaziçi University Cooperative)


***

####SWE 573 Software Development Practice
####Stakeholders:Boğaziçi University Cooperative(Dr.Suzan Üsküdarlı), Sabri Eker
#####Version : v1.0
#####Publish Date: 20-Feb-2016
***
1. **Introduction**
    1. **Purpose**

     Boğaziçi University Cooperative(BU Coop) aims to provide better products for its members from all around the Turkey which are produced by other cooperatives. Overall works (sales, transportation, communication etc.) are done by volunteer members. Cooperative requires a website to communicate with all members for events, sales and announcements. Also Cooperative wants to track its sales and stocks which are done by members.   

     This document intend to consolidate the requirements of BU Coop for a brand new Web Portal. This portal shall be used by whole community to communicate, to track sales and to share latest news. 

     This document will be used as a reference for design,development and test phases. 

    2. **Intended audience**

     This document is prepared for stakeholders to achieve common understanding.

2. **Overall Description**

    1. **Product perspective**
     
     Intended portal will offer better communication, transparency and easy-to-use-app to its members via internet by privileged users        
    
    2. **Product functions**
     
     Portal shall provide following functionalities to users;

	  	* **User Functionalities :**Portal shall support Member, Salesperson and Manager user types with different privileges for different actions which can be done.
	  	* **Producer Functionalities:**Portal shall provide Producer Pages with several properties which shall be managed by Manager users.
	  	* **Product Functionalities:**Portal shall provide Product Pages with a detailed manner and different actions for different users. For example, members shall view product details, on the other hand salesperson shall view details and add them to shopping carts of members for payoff.
	  	* **Sales Functionalities:**Salesperson shall create shopping carts for members, add several Products according to their quantities and system shall calculate the total amount of products which are on the shopping cart. And sales only shall be paid with Cash option. Other options are not required. 
		* **Event Page Functionalities:**Manager users shall create Event pages with detailed manner.
		* **Announcement Page Functionalities:**Manager users shall make several announcements to members via an announcement page.

     Details of these functionalities will be covered at Chapter 4.

    3. **User classes and characteristics***
	 
	 Portal will be used by well educated users which have minimum knowledge about web applications. However portal shall provide simple pages which doesn't require extra training.

	4. **Design/implementation constraints**
	 
	 Portal shall be accessible via internet over browsers.
	 Portal shall be independent of operating systems and support following browsers versions; Internet Explorer 8+, Chrome 39+, Firefox 25+ and Safari 6+.
	 Portal shall support following infrastructures; Tomcat Application Server, Mysql and Java. Open source libraries can be used with appropriate licences.
	 
	5. **Assumptions and dependencies**
	 
	 In this version, printer related requirement is not provided by stakeholders. 
	 	 
3. **System Features**

	Portal shall support four different types of users with different type of accessibility features. And users can be member of any of these roles. Ex: a user can be member,salesperson and manager.
	 
	1. **Manager User Features**
	
	  Manager users are administrator of the system and they should be allowed for below actions;

	  	* All actions which can be done by Member users.
		* Approve/Deny member registration. With approval member user shall have an id number.
		* Track stock of products
		* Track sales via user defined time range. 
		   
	  Manager users shall not be allowed for below actions;
	    * Modify shopping carts, 
		* Modify history data
		* Access to users passwords.
		
	2. **Salesperson User Features** 
	 
	 In addition to member users' actions,salesperson shall create sales for members.
	 	 
	3. **Member User Features**
	 
	  Member users shall allowed for below actions;
	   
	   * Register to system with their boun email address, name-surname.
	   * Login to system after approval by Managed users. 
	   * Request password update when it is forgetten.
	   * Apply for work announcements
	   * Attend events.
	   * Comment events. 
	   * Upload photo to events, if member is attended.
	   * Manage their profile pages with Name,Surname, Description, Birthday, email, photo.
	   * Manage profile details privacy by availability for public, members or nobody.
	   * View old shopping carts.
	   * Rate products from 1 star to 5 stars.
	   * Comment on items with experiences, recipes, as free text area.
	   * All actions which can be done by public users.
	
	4. **Public User Features**
	  
	   * View Product details.
	   * View Producers details.
	   * View all type of announcements details.
	   * View Event pages.
	   * View Announcement pages.	
	   * Purchase as anonymous.
	   
	5. **Producer Features**
	 
	 Portal shall provide Producers' pages managed by manager users. Page should have below features;
	   
	 * **Name :** It can be individuals or groups (i.e. other cooperatives)
	 * **Description :** general information about producer.
	 * **Location :** Free text area with 255 character. City and town should be given.
	 * **Photos :** Photos of producer/workplace/farm.
	   
	6. **Product Features**
	 
	 Portal shall provied a detailed Product page with below properties.
	 
	 * **Name :** Name of the product.
	 * **Stock :** Amount of the product, will be provided by manager user. Can be view by other users.
	 * **Category :** Which category it belongs.
	 * **Quantity :** Products can may be based on weight, size, or quantity. It should be identified by manager user and view by other users.
	 * **Price:** Manager user will identify the price of the product for public and member users. They can specify specific price or percentage for member users.
	 * **Producer :** Producer Name and Location of the product should be shown and linked to Producer page
	 * **Description :** General information about the product.
	 * **Rate :** Average rate of the product given by member users who bought the product. If it has not rated, it should be stated as 'not rated yet'. And viewable by all type of users.
	 * **Comments:** comments shared by member users via free text area. It should be availabe for public users for view. It can not be modified after submit.
	 * **Photo :** Photo of the product.
	 * **Specific Properties :** Like Organic, Free range etc.
	
	7. **Sales Features**
	 
	 Portal shall provide creating shopping carts for only to salesperson users. Sales feature shall have below features;
	   
	 * **Member user :** should be selected from list. If it is public user, it should be blank.
	 * **Items:** Salesperson should select items from Product list, identify quantity and add to the cart.
	 * **Calculate:** when salesperson hits calculate action, system should show total price of the shopping cart.
	 * **Finalize :** After salesperson receive money as cash, end of the shopping session salesperson finalize the session. And sold shopping cart is added to Members shopping carts list if it is not public user.
    
	 Scenario will be shared.
	 
	8. **Event Page Features**
	 
	 Manager users shall manage event pages with below properties.

	 * **Name :** Name of the event.	
	 * **Description :** Details of the event.
	 * **Time :** Start and End date,time information.
	 * **Attendants :** Member users who applied for this event.
	 * **Type :** Events can be work or trip, it should be selected.
	 * **Photos :** Manager users and attendant Members can upload photos of trip event.
	 * **Comments :** Members can state comments for event. And these comments only available for member users.
	
	9. **Announcement Page Features**
	
	 Manager users shall manage announcements  such as: “Fresh Eggs from Gebze arrived. Come and get them before they are all gone.”. These announcements should be seen at announcement page.

	10. **Report Features**
	 
	 Total sales per product and cumulative, sold items per product and general total over user defined time range should be viewed as a table and bar graph by member users,salesperson users and manager users.
	
	11. **Product Categories Features**
	 
	 Manager users should be able to modify Categories which is used for Product details. 
	 
	 
5. **Other Nonfunctional Requirements**

	1. **Safety requirements**
	
	 Sales data can not be modified by any kind of users.
	 Users' password shall be stored as encrypted and can not be modified by any other users.
	 
	2. **Project documentation**
	 
	 In the all phase of the project, required documentation will be shared at [SWE573 Repository](https://github.com/sabrieker/swe-573) website.
	 
	3. **User documentation**
    
	 System should be easy-to-use by all educated users.

6. **Prototype**


![Draft Prototype](https://raw.githubusercontent.com/sabrieker/swe-573/master/home-page.jpg)	 
***