Welcome to the API documentation wiki!

## Copyright
© Copyright 2017 XYZ Company

### Legal Notices
_©Copyright 2017 XYZ Development Company, Confidential computer software. Valid license from XYZ required for possession, use or copying. Consistent with FAR abc, Commercial Computer Software, Computer Software Documentation, and Technical Data for Commercial Items are licensed to the ABC country. Government under vendor’s standard commercial license._
_The information contained herein is subject to change without notice. The only warranties for XYZ products and services are set forth in the express warranty statements accompanying such products and services. Nothing herein should be construed as constituting an additional warranty. XYZ shall not be liable for technical or editorial errors or omissions contained herein._

# Chapter 1. Describing the System  
  
![image](https://github.com/user-attachments/assets/cfb83db1-89d1-488c-b472-8a3b0a00e136)  
  
The system includes:  
  
* The Active Directory Server Schema: Contains directories and databases.
* The Active Directory Server Schema Manager, and
* A Schema Loader: Loads the registries in the schema’s directory into the Schema Manager.

The administrators and users use the Active Directory API to connect to, manage, manipulate and secure the data between the API and:  
  
* One or various Active Directory servers, the server schema directories and databases, and
* The applications at the endpoints- devices like desktops, laptop, tablets  
  
The API uses Java methods to access, manipulate and secure the resources (data entities). The server, the API and your application will make requests and parse the responses. We have interspersed descriptions of features with snippets of code.  
  
## Active Directory Server Schema Management
  
Every Active Directory server essentially has a schema that is used to define its accepted data elements along with rules for their usage (syntax). 
  
An Active Directory Schema is a complex combination of many schema elements. Here we will define those schema elements and how to organize them. Later, we will explain how to leverage the schema on the client side.  
  
![image](https://github.com/user-attachments/assets/c35bf2aa-c173-4855-b667-fd356c7d05f9)  
  
### Schema Manager
  
The API and the Active Directory server components must synchronize so that the schema elements are available for access and use. A Schema Manager controls the activities. It hides the internal structure of the schema objects from the users.  
  
Contents:  
  
1. SchemaObjects
i. AttributeTypes
ii. ObjectClasses
iii. Syntaxes
iv. MatchingRules
v. DITContentRules
vi. DITStructureRules
vii. MatchingRuleUses
viii. NameForms
ix. DS Schema Elements
2. Registries
3. SchemaLoader  
  
#### Architecture - JAVA Object Oriented Schema
  
A Schema Manager is a complex structure that contains helper classes.  
  
This structure consists of three groups:  
  
* The elements stored in the SchemaManager.  
_Example_: AttributeTypes , ObjectClasses, and so on.  
  
* The containers called Registries in which those elements- the SchemaObject instances are stored,  
Explanation: The registries are like a map that returns the reference to a Schema Element according to its name or Object Identifier (OID).  
  
OID : Each Schema Element is defined by one of its names or OID. The OID must be unique across all schema elements, when the name can be used in different schema element (for instance, the AttributeType or ObjectClass)  
  
and  
  
* The classes used to initialize the SchemaManager, called the SchemaLoader - which comes in various flavours  
  
The server has one instance of a SchemaManager, which is used internally, and users are not allowed to control it. On the client side, you can load a SchemaManager either from the server (which will be a duplicated instance), or from existing schema files. We can even create a brand new SchemaManager and fill it with anything needed.  
  
#### Create New or Access an Existing SchemaManager
  
The very first thing we do to access the schema elements is to gain access to the SchemaManager. This can be done in 4 ways:  
  
You can:  
  
* Connect to an Active Directory server - and load the schema from it  
  -or-  
* Use a default SchemaManager - with default schema elements  
  -or-  
* Create a SchemaManager - and load the schema elements from a destination  
  -or-  
* Create a SchemaManager from scratch - and load it with the elements you want  
  
#### Using SchemaManager  
  
Let us first assume you have an instance of a SchemaManager (we will see later how to get such an instance).  
  
SchemaManager  
  
SchemaObjects  
  
1. AttributeTypes: The AttributeType SchemaObject contains numerous parameters:  
  
|Sr.No. | Type    | Description                                            |
|-------|---------|-------------------------------------------------------|
| 1.    | Number  | Double- precision floating-point format in JavaScript |
| 2.    | String  | Double-quoted Unicode with backslash escaping         |
| 3.    | Boolean | True or False                                         |
| 4.    | Array   | An ordered sequence of values                         |

##### Methods
  
i. getSyntaxName() : Returns the associated Active Directory Syntax instance's name  
  
ii. isOperational() : tells if the AttributeType is an operational attribute (one of DIRECTORY_OPERATION, DISTRIBUTED_OPERATION and DSA_OPERATION) (*DSA is the Digital Signature Algorithm)  
  
**NOTE**: An AttributeType may inherit some characteristics from a SUP AttributeType.  
_For example_: the Syntax, MatchingRules, and so on. If you don't define the characteristics for a given AttributeType, they are inherited from its parent - if there is one.

2. ObjectClasses: The ObjectClass represents the list of mandatory and optional AttributeTypes.

Description:

`ObjectClassDescription = LPAREN WSP`  
     `numericoid                 ; object identifier`  
     `[ SP "NAME" SP qdescrs ]   ; short names (descriptors)`  
     `[ SP "DESC" SP qdstring ]  ; description`  
     `[ SP "OBSOLETE" ]          ; not active`  
     `[ SP "SUP" SP oids ]       ; superior object classes`  
     `[ SP kind ]                ; kind of class`  
     `[ SP "MUST" SP oids ]      ; attribute types`  
     `[ SP "MAY" SP oids ]       ; attribute types`  
     `extensions WSP RPAREN`  
  
 `kind = "ABSTRACT" / "STRUCTURAL" / "AUXILIARY"`

Each ObjectClass as a type (ABSTRACT, STRUCTURAL or AUXILIARY) and may inherit from another ObjectClass.
NOTE: You may have an optional AttributeType defined in a parent, which is made mandatory.
The available methods are :
i. getMayAttributeTypeOids() : gets the list of optional AttributeTypes (proper and inherited)
ii. getMayAttributeTypes() : gets the list of optional AttributeTypes' OID(proper and inherited)

3. Syntaxes
The ActiveDirectorySyntax class implements the ActiveDirectory Syntaxes schema objects. Syntax defines constraints applied to the AttributeType value.  
Here is the RFC description of a Syntax:  
  
`SyntaxDescription = LPAREN WSP`  
     `numericoid                 ; object identifier`  
     `[ SP "DESC" SP qdstring ]  ; description`  
     `extensions WSP RPAREN      ; extensions`   
  
The important part of the Syntax is its OID which is used in the AttributeType and MatchingRule.  
  
In order to enforce a Syntax, the Active Directory API is associated with a SyntaxChecker, which is a Java class).  

Methods:  
  
There are the two important methods that you might require:  

i.	getSyntaxChecker() : retreive the associated class that is used to check a syntax  
ii.	isHumanReadable() : tells if the AttributeType is a String or a byte[]  
  
#### Directory  
A Directory contains:  
i. A registry per SchemaObject,  
ii. A Global registry which is used to retreive a SchemaObject from its OID (the OID is unique), and  
iii. A list of the loaded schemas.  
So, a directory is the data centre of the SchemaManager.  
  
###### Registries
SchemaObjects are stored in and retrieved from Registries.  
When you call SchemaManager.getAttributeType(String), the SchemaManager will look into the AttributeTypeRegistry for the AttributeType instance associated with the name or OID.  
**NOTE**: You typically will not require to manipulate this class.  
#### SchemaLoader
The SchemaLoader is a utility class that loads a Schema into the SchemaManager. It comes in many flavours, depending on the source containing the Schema.  
  
  
# Chapter 2. Active Directory API
  
## Logic
The Active Directory Server -Java Virtual Machine counter-stack calls the sub-schemas in the API heap. The sub-schemas, in essence, contain Java classes that enclose objects. Methods access these classes and objects.  
Conversely, the API too calls classes in the server.  
  
This logic applies to the APIs interactions with the clients – the end-point devices- the laptops, desktops, mobile phones.  
Thus, this is the flow of the requests, responses and security between the Server, the API and the clients.  
  
## Interrelation between Active Directory Server, API and Client: Data Structures using JAVA  
**Note**: (source code is .java) and (API level-.javac- compile stage) Class-Objects-Methods  
   
How JVM Data Structures access Class-Objects-Methods  
  
![JVM Data Structures access Class-Objects-Methods](https://github.com/user-attachments/assets/0e232de9-37c5-460e-9935-6c12204fd59a)  
  
This is elaborated in the subsequent sections:
* Active Directory API Security
* Active Directory Requests and Responses
_Active DirectoryConnection class_  

### The Active Directory API Rationale: Using Data Structures  

We created a Java API for the Active Directory servers and clients accessing the directory and its sub-directories.  
We had to communicate with other Active Directory servers, so we developed our own _Active DirectoryConnection class_. This was the first step toward a full Java API specifically designed for Active Directory usage on the Java platform.  
  
#### Key Features
Key features of the new Active Directory API:
1. A complete coverage of the Active Directory protocol
2. A schema aware API
3. An easy to use API
4. An API taking advantage of the new Java construction (generics, ellipsis, NIO)  

#### Result
Our newly defined API fulfils all of these objectives.  
We have delivered a powerful new Java Active Directory API that is available for everyone to use, including our sub-projects.  
Preparation to code
The XYZ Directory Active Directory API requires Java 7 or higher.  
  
Secondly, you must download the API. This package contains the Active Directory API plus all of its dependent jars (like commons-lang, ...).  
  
If you are using Maven, add the following dependency on api-all.jar:  
`<dependency>`  
`<groupId>org.directory.api</groupId>`  
`<artifactId>api-all</artifactId>`  
`<version>${ activedirectory-api-version}</version>`  
`</dependency>`  
 
## Usage: Data Structures
  
### AdministrativePoint  
  
An AdministrativePoint is an entry in the Directory Information Tree (DIT) which is associated with some AdministrativeArea.  

We support 4 roles:
* ACI (Access Control Item)
* Collective Attributes
* SubSchema
* Triggers
We also have three types of _AdministrativePoint_s:
* Autonomous AdministrativePoint (AAP)
* Specific AdministrativePoint (SAP)
* Inner AdministrativePoint (IAP)  
  
Each of the roles has one of the 3 'flavors' (except the SubSchema which has only 2 flavors). So we have the following classes:  
* AccessControl  
o AccessControlAAP  
o AccessControlSAP  
o AccessControlIAP  
* CollectiveAttribute  
o CollectiveAttributeAAP  
o CollectiveAttributeSAP  
o CollectiveAttributeIAP  
* Subschema  
o SubschemaAAP  
o SubschemaSAP  
* Triggers  
o TriggerExecutionAAP  
o TriggerExecutionSAP  
o TriggerExecutionIAP   
  
These classes store the following information:  
1. dn : The DN of the root entry for this administration point.
2. uuid : The associated entry UUID
3. role : The Administrative role
4. parent : The parent (if any) AdministrativePoint
5. children : All the descendant of this AdministrativePoint 
