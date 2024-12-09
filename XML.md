1) what is XML?
:: "eXtensile markup Language"
--> designed to be both human- and machine-redable
Why study XML? :: important role in many different IT systems, often used in distrubtin data over the internet

2) Princples of XML :: 
    - XML itself DOESN'T actually do anything. If you have a email coded in a XML, you only have information wrapped in tags and still need to do the send, recieving, 
    storing, and display of it.
        --> in comparison to HTML, XML was designed to carry data while HTML was designed to display data. Additionally, XML tages are not predefined like HTML tags. 
        The author of the XML file must defind these tags and document struture. 

    - XML is extensible :: the addition or removeable of features will most likely notmess up the ability of a application to run.   
        + If we had a note: 
            <note>
                <to>Tove</to>
                <from>Jani</from>
                <body>Don't forget me this weekend!</body>
            </note>

        Then we had a application that extracted the <to>, <from>, and <body> elements from the XML document to product a cute little note. If we are to add some
        extra elements later on such as date, the application won't break as the program will still be able to find the <to>, <from>, and <body> elements.       
    - XML simplies things :: XML stores data in plain text format allwoing for software- and hardware-independent way of storing, transporting, and sharing data

3) XML Tree
    --> XML documents form a tree sturcture starting from the root elemeent, which has childern elements/sub elements that have childern. Siblings are sub elements that 
    are the same level.
    --> XML uses a self-describing syntax  

    EXAMPLE 1:
    <?xml verison="1.0" encoding="UTF-8"?>  //prolog defines the XML verison and the character encoding
    <bookstore>                             //the root element
    <book category="cooking">               //starts <book> element

    <title lang="en"> Everyday Italian </title>  //<book> element has 4 child elements: <title>, <author>, <year>, <price> 
    <author> Giada De Laurentiis </author>  
    <year> 2005 </year> 
    <price> 30.00 </price>

    </book>                                 //ends book element 


4) XML Syntax rules 
    1. XML documents must have a root element :: have one root element that is the parent of all other elements
        --In example 1, the root element is <bookstore>

    2. XML prolog :: while this is optional, if there is one (the below line) it needs to be at the top of the document.
        <?xml version="1.0" encoding="UTF-8"?>

        - they can contain international letters, letters from different alphabets
        - to avoid errors you must include the encoding used or save your XML file as UTF-8. UTF-8 is the default character encoding for XML, HTML5, CSS, Javascript, PHP, 
        and SQL. 
    
    3. all XML elements must have a closing tages 
        <book> </book>
    
    4. XML Tags are case sensitive :: <Letter> is different from <letter>. So opening and closing tags, aka start and end tags, must be written with the same case.         

    5. XML elements must be properly nested :: the order of opening tages should the opposite order of closing tages. Like an onion, layered.
        Proper nested :: <b><i> The text is bold and italic </b></i>
        imporer nested :: <b><i> The text is bold and italic </i></b> 

    6. XML attributes values must always be quoted :: like HTML the attributes are in name/value pairs. They can either be " or ' quotes. 
        <book tile="raw Shark texts">           //the attribute name is title and its value is "raw shark texts"
        <person name='George "Shotgun" Ziegler'>   //use single quotes if the attribute uses ""
        <apple nikename="Grand &quot;yellow&quot; apple">  //you can use character entities 
        
    7.Entity References :: some characters have special meaning in XML. Such as the < which denotes the start of an element. You can use the following below in replace of 
    < or even & since you can't use that
        symbol          replacement         meaning 
        <               &lt;                less than
        >               &gt;                greater than
        &               &amp;               ampersand
        '               &apos;              apostrophe      
        "               &quot;              "

        EXAMPLE 1 :: 
        Wrong :: <message> salary < 1000 </message>  
        right :: <message> salary &lt; 1000 </messsage>


    8. comments :: below is how to make a comment. Keep in mind that you can not use "--" in your comments.  
        <!-- This is a comment --> 

    9. White-space is preserved :: mutliple whitespaces will not be condensed into one.  


5) XML Elements
    DEF :: everything from the elment's starting tag to the element's ending tag, including such tags. An element can contain text, attributes, other elements, or a mix of
    such.   

    EXAMPLE 1 ::
    
    <bookstore>
        <book category="children">
            <title>Harry Potter</title>
            <author>J K. Rowling</author>
            <year>2005</year>
            <price>29.99</price>
        </book>
        <book category="web">
            <title>Learning XML</title>
            <author>Erik T. Ray</author>
            <year>2003</year>
            <price>39.95</price>
        </book>
    </bookstore>

    In the above example ::
    <title>, <author>, <year>, and <price> have text content because they contain text like 29.99
    <bookstore> and <book> have element contents becuase they contain elements
    <book> has a attribute (category= "childern" or catergory="web" )  


    ////Empty elemennts
        --if an element has no content it is said to be empty. They can have attribute however. 
        <element> </element>

        ----Additionally, you can have self-closing tags 
        <element />

    ////Naming rules
        elements names...
            1. are case sensitive (def is above)
            2. must start with a letter or underscore
            3. cannot start with the letter xml (or XML, or Xml, etc.)
            4. can contain letters digits, hyphens, underscores, and periods
            5. cannot contain spaces
            -- other than that any name can be used as there are no reserved words in XML    

       ////best naming practices
            -- create descriptive names :: <person>, <firstname>, <lastname> 
            -- short and simple names :: <book_title> not like :: <the_title_of_the_book>
            -- avoid "-"    :: with "first-name", some software may think you are subtracting "name" from "first"
            -- avoid "."    :: with "first.name", some software may think that "name" is a property of the object "first"
            -- avoid ":"    :: colons are reserved for namespaces (more later) 
            -- you can use non-english words, but watch out for problems if your software doesn't support them

        ////Naming conversions
            style           example         description
            lower case      <firstname>     All letters lower case
            upper case      <FIRSTNAME>     All letters upper case
            snake case      <first_name>    Underscore separates words (commonly used in SQL databases)
            pascal case     <FirstName>     Uppercase first letter in each word (commonly used by C programmers)
            camel case      <firstName>     Uppercase first letter in each word except the first (commonly used in JavaScript)


6) XML attributes
    ::
source :: 
+ W3schools XML :: 

Later learn: 
    + character encoding :: https://www.w3schools.com/charsets/default.asp