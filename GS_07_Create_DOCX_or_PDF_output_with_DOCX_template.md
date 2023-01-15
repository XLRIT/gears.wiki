Any good application is able to automatically produce documents in the form of (PDF or DOCX) files. When using GEARS this has been made really easy, by simply specifying the information that should be in the document and provide a MS Word document (a DOCX file) as a template. 

Let's try to add a document, say an invoice, as one of the results of the order products process: 

# 1. Table of content

- [1. Table of content](#1-table-of-content)
- [2. Specify the information that should be in the document](#2-specify-the-information-that-should-be-in-the-document)
- [3. Create a DOCX template](#3-create-a-docx-template)
- [4. Add Documents to the main menu](#4-add-documents-to-the-main-menu)
- [5. Try out the result](#5-try-out-the-result)
- [6. Adding formatting](#6-adding-formatting)
- [Good to know about DOCX to PDF conversion](#good-to-know-about-docx-to-pdf-conversion)
- [7. Tidy up and commit/sync your work](#7-tidy-up-and-commitsync-your-work)
- [8. Do it yourself](#8-do-it-yourself)
  - [8.1. Situation: You already have a process to Enlist in special courses](#81-situation-you-already-have-a-process-to-enlist-in-special-courses)
  - [8.2. Assignment: Create a list and detail for this and add a link](#82-assignment-create-a-list-and-detail-for-this-and-add-a-link)

# 2. Specify the information that should be in the document

Documents are simply end results that processes should produce. To specify this end result we have to specify the information that should be in the document and we should specify the document itself, which basically is a template. Follow these steps to specify the information part:

1. Add a new result the file `Order products.sn` by adding the following text in the `results in:` section:
```
    and
    "invoice document is created"
```
2. Let's add a new file called `documents.sn` in folder `specs` and fill this with the following text:
```
reusable definitions

"invoice document is created" =
    one INVOICE_DOCUMENT in DOCUMENTS is created with:
       type       = 'pdf'
       title      = 'Invoice for {CUSTOMER.full_name} - {ORDER.created_at}'
       filename   = 'Invoice for {CUSTOMER.full_name} - {ORDER.created_at}.pdf'
       template   = '/templates/invoice.docx'
       parameters = "invoice information"

"invoice information" =
    {
        buyer_name:   CUSTOMER.full_name,
        date_ordered: ORDER.created_at,
        grand_total:  ORDER.total,
        lines:        "ordered products information"
    }

"ordered products information" =
    for each L in ORDER.LINES:
        {
            name:     L.PRODUCT.name,
            price:    L.PRODUCT.price,
            quantity: L.quantity,
            subtotal: L.total
        }
```
This is the first time you have created a separate file that contains reusable definitions, in other words, reusable requirement specs that can be used from any other `sn` file. Besides that it is really good that you can reuse requirements, it is also a really good way to put different requirements in different files so that they are grouped together in a logical way, such as grouping all document related requirements in one `sn` file. 

Here is some extra explanation of the different parts we see in this file:

Line | Explanation
---- | -----------
 `reusable definitions`| All reusable definitions should start with this line
 `one INVOICE_DOCUMENT in DOCUMENTS is created with:`| This is were you specify the actual creation of a result, but this time you create a result in one of the [default GEARS entities](https://gitlab.com/xlrit/gears/generator/-/blob/master/src/main/resources/gears/default_entities.sn) being a new element in `DOCUMENTS`.
 `type       = 'pdf'`| As for any other created result you have to specify how its attributes are filled. In this example you are filling `type` which (for now) can be either `pdf` of `docx`. 
 `title      = 'Invoice for {CUSTOMER.full_name} - {ORDER.created_at}'`| Here you specify what the title is of this document as it will be shown in the application. This is also the first time you are using curly braces `{..}`. These are placeholders. In the application all placeholders are replaced with the value you specify inside of those placeholders. This example has 2 placeholders. </br> The first will be replace by the actual value of the `CUSTOMER.full_name`. The `CUSTOMER` refers to the actual `USER` that gave the input when you specified previously with`input from CUSTOMER`. </br> The second will be replaced by `ORDER.created_at`. The `ORDER` refers to the created order you specified previously with `one ORDER in ORDERS is created with:` previously.
 `filename   = 'Invoice for {CUSTOMER.full_name} - {ORDER.created_at}.pdf'`| The filename when you download this document from the application.
 `template   = '/templates/invoice.docx'`| A link from the `resources` folder to the template you wil be using to create this document, which will be explained later.
 `parameters = "invoice information"`| This is the start of the specs that define the information that should be in the document. We often use tuples for that, which are a set of key:value combinations, in which the key is just a name and the value can be any value ranging from text, date values to list. Below are examples of both. 
 ` buyer_name:   CUSTOMER.full_name,`| all information needed in the document is defined in a tuple, which is a set of key:value pairs. This is the first key:value pair. Left of the `:` is the name of the key (in this example `buyer_name`) and to the right is the specification of the value (in this example `CUSTOMER.full_name`).
 ` lines:        "ordered products information"`| A value in a tuple can also be a list. When it is a list, we often use definition titles for that which you have used before. In this example the definition of that list is `"ordered products information"`.
 `for each L in ORDER.LINES:`| This specifies a list based on all `ORDER.LINES` (so all LINES of the one ORDER that this process has created). Each of these `ORDER.LINES` you called `L` so you can refer to it when you build op this list in the rest of this specification.
 `name:     L.PRODUCT.name,`| when building up the information inside this list, you can use the same **key** **value** trick we used earlier. In this example the **key** you called `name` and the value you specified as `L.PRODUCT.name` which is the `name` of the `PRODUCT` of this `L`.

1. Do a **GEARS: Generate**.

This should produce 2 errors: 
* `type ORDER has no attribute 'total'`
* `type ORDER_LINE has no attribute 'total'`

To resolve this we must add these attributes to the `LDM.sn`. 

4. In the `LDM.sn` add the following line to the end of the definition of the entity `ORDER_LINE`:
```
    total        : number(10,2) = quantity * PRODUCT.price
```
5. And the following line at the end of the definition of the entity `ORDER`:
```
    total        : number(10,2) = sum(LINES.total)
```
This is the first time that you are defining a **calculated attribute**. The definition is similar to a normal attribute but it ends with `=` followed by a calculation. In this calculation you can use all attributes of this entity such as `quantity`. You can even use paths from this entity to attributes of other entities using relational attributes such as `PRODUCT.price` and `LINES.total`. You can even use all sorts of functions as described [here](https://docs.google.com/document/d/1BF1Dj4ri55FIFwNq4oYdSJ1XdXootwkb3axB0hPiVJM/edit#heading=h.fyqpjrwdqmfn) such as the function `sum` which in this example sums up the `total`'s of all `LINES` of an `ORDER`.

6. Do a **GEARS: Generate**.

All errors should be gone now. Time to create a DOCX template.

# 3. Create a DOCX template

I assume that you know how to create a MS Word document using MS Word, so no explanation about that. Here is what you need to do:

1. Create a subfolder called `templates` in the folder `resources`. 
2. Create a MS Word document called `invoice.docx` in this `templates` folder that looks a bit like this but DO NOT yet add the **Merge Fields** (the parts between « and »). We'll add those in the next step.

![](img/2022-10-20-14-23-08.png)

3. For every **Merge Field** you need to add do the following:
    - Put the cursor at the location you want
    - Click menu **Insert \ Quick Parts \ Field**.
    - Under **Field names** choose **MergeField**.
    - Under **Field properties \ Field name** fill in the text inside of the **<<...>>** as you can see in the previous picture of the Word document. For instance the first one would be **$buyer_name** as in this screenshot:
![](img/2022-10-20-14-36-08.png)
    - Press button **OK** to add the merge field to the document. 

For easy copy paste this is a full list of the values to copy paste into **Field name** including some explanation:

Field name | Explanation
---------- | -----------
`$buyer_name` | You can refer to a piece of information by putting `$` followed by the **key** of that piece of information as you specified it in the previous chapter. In this example the key is `buyer_name`. 
`$date_ordered` | same as for `$buyer_name`.
`@before-row#foreach($l in $lines)` | This is the start of a repetition. In this example `$lines` refers to the **key** `lines` as specified in the `.sn` file. As this is a repetition, this **key** must contain a list. The `$l` is just a name you give for each item in that list so you can refer to each item from other locations in the document.
`$l.name`, `$l.price`, `$l.quantity`, `$l.subtotal` | With this `$l` you can access any **key** that you have specified in this list in the `.sn` file. In this example the **key**'s `name`, `price`, `quantity` and `subtotal`. 
`@after-row#end` | each repetition ends with this merge field.
`$grand_total` | same as for `$buyer_name`.

# 4. Add Documents to the main menu

In the current application we only have menu items for **Start**, **My orders** and **Products**. We'll have to add **Documents** as well to be able to access the documents the application will create. Follow these steps:

1. In file `menu.json` add the following text right after the last closing curly brace `}`:
```
,
    {
      "key":  "documents",
      "ref":  "default:documents"
    }
```
And that is it. We have now added this default menu item. As it is default this menu item will already have its own icons. You therefore do not have to provide any icons.

# 5. Try out the result

Let's see what the result looks like:

1. Do a **GEARS: Copy Resources**.

This is the first time you are using the Copy Resources build task of the VS Code GEARS extension. This task will only copy the content of the `resources` to the sources that GEARS generated earlier when you did a **GEARS: Generate**.

2. Do **GEARS: Run application** and a **GEARS:Load data** and execute the process **Order products**.
3. Click menu **Documents** an click on the extra document that should be created just now.

The result should look a bit like this:

![](img/2022-10-20-18-37-20.png)

It already looks pretty good. But as you can see, we may want to adjust the way the order date looks like and the way the currencies look like. We'll do that in the next chapter. 

# 6. Adding formatting

For now the best way is to change the formatting in the `.sn` files where we define the information that should be in the document. Let's do that now:

1. In file `documents.sn` make the following changes:

Old | New | Explanation
--- | --- | -----------
`ORDER.created_at` | `to_text(ORDER.created_at, 'eeee d MMMM uuuu','nl')` | We use the very powerfull `to_text` function (as described in[ SN3 functions](https://docs.google.com/document/d/1BF1Dj4ri55FIFwNq4oYdSJ1XdXootwkb3axB0hPiVJM/edit#)) to format the `ORDER.created_at` timestamp to a nice looking date in a Dutch (`nl`) format. I strongly advise you to full read about this powerful function because it can do an awefull lot without much effort.
`ORDER.total` | `"to currency {ORDER.total}"` | Because we have multiple pieces of information that are currencies, it is a good idea to use one definition that formats these currencies the same way. This is were we use this one definition for `ORDER.total`.
`L.PRODUCT.price` | `"to currency {L.PRODUCT.price}"` | Ditto but now for `L.PRODUCT.price`
`L.total` | `"to currency {L.total}"` | Ditto but now for `L.total`

2. At the end of the file `documents.sn` add the following definition:
```

"to currency {c}" =
    to_text(c, '€ #,###','NL')
```
3. Do a **GEARS: Generate**, **GEARS: Run application** and a **GEARS:Load data** and execute the process **Order products**.
4. Click menu **Documents** an click on the extra document that should be created just now.

The resulting document should now look a bit like this:

![](img/2022-10-21-12-24-41.png)

As you can see the values have been formatted nicely. 

# Good to know about DOCX to PDF conversion

Converting a DOCX file to a 100% matching PDF is inherently complex and has not been resolved fully by the open sources community yet. 

Most of the time this is not a big deal. For instance if you take a close look at your DOCX template you will see that the text in the header of the table is slightly higher versus the same text in the PDF document. It is often not worth it to try to fix this. 

But if a client is hellbound on a document having exact measurements with millimeters accuracy, then we may have to use a different approach (for instance with [Jaspersoft Studio](https://community.jaspersoft.com/project/jaspersoft-studio) which will be explained somewhere else in the GEARS Wiki).

# 7. Tidy up and commit/sync your work

Same as you did at the end of [GS_03_Create_first_working_app](GS_03_Create_first_working_app) but in short:
1. Kill all tasks
2. Give your work a good commit message
3. Click the blue **Commit** button
4. Click the blue **Sync Changes** button. 

# 8. Do it yourself 

Let's expand an existing process to also produce a nice PDF document as proof that parents have enlisted students in special courses. 

## 8.1. Situation: You already have a process to Enlist in special courses

You should already have a process to enlist in special courses as yoou created in the assignment [GS_05_Create_multiple_results](GS_05_Create_multiple_results).

## 8.2. Assignment: Create a list and detail for this and add a link

Go ahead and:
- Add a new result to this procesing, being an overview of the special courses that were enlisted during this process. 
- This document should contain:
  * the full name of the student
  * the date of enlisting
  * A table with a list of all special courses the student was enlisted in during this process.

Slightly more interesting expansion of this assignment: change it that this list is of **all** courses this student was enlisted in (so not just during this process).