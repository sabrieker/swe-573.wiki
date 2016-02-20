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

     *  User Functionalities

        Portal shall support Member, Salesperson and Manager user types with different privileges for different actions which can be done.

     *  Producer Functionalities

        Portal shall provide Producer Pages with several properties which shall be managed by Manager users.

     *  Product Functionalities

        Portal shall provide Product Pages with a detailed manner and different actions for different users. For example, members shall view product details, on the other hand salesperson shall view details and add them to shopping carts of members for payoff.

	 *  Sales Functionalities

        Salesperson shall create shopping carts for members, add several Products according to their quantities and system shall calculate the total amount of products which are on the shopping cart. And sales only shall be paid with Cash option. Other options are not required. 

     *  Event Page Functionalities

        Manager users shall create Event pages with detailed manner.

     *  Announcement Page Functionalities

        Manager users shall make several announcements to members via an announcement page.

     Details of these functionalities will be provided at Chapter 4.

    3. **User classes and characteristics***
	 
	 Portal will be used by well educated users which have minimum knowledge about web applications. However portal shall provide simple pages which doesn't require extra training.

	4. **Design/implementation constraints**
	 
	 Portal shall be accessible via internet over browsers.
	 Portal shall be independent of operating systems and support following browsers versions; Internet Explorer 8+, Chrome 39+, Firefox 25+ and Safari 6+.
	 Portal shall support following infrastructures; Tomcat Application Server, Mysql and Java. Open source libraries can be used with appropriate licences.
	 
	5. **Assumptions and dependencies**
	 
	 In this version, printer related requirement is not provided by stakeholders. 
	 
3. **System Features**

	1. **User Features**
	 
	 Portal shall support three different types of users with different type of accessibility features.

	2. **Producer Features**
	 
	 Portal shall provide Producers' pages.
	
	3. **Product Features**
	 
	 Portal shall provied a detailed Product page with below properties.
	
	4. **Sales Features**
	 
	 Portal shall provide extra functionality to salesperson users for creating shopping carts for members.
    
	5. **Event Page Features**
	 
	 Manager users shall manage event pages with below properties.
	
	6. **Announcement Page Features**
	
	 Manager users shall manage announcements with below details.

5. **Other Nonfunctional Requirements**
	2. **Safety requirements**
	3. **Security requirements**
	4. **Software quality attributes**
	5. **Project documentation**
	6. **User documentation**

***