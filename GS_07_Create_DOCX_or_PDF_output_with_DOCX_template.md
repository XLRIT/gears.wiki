Any good application is able to automatically produce documents in the form of (PDF or DOCX) files. When using GEARS this has been made really easy, by simply specifying the information that should be in the document and provide a MS Word document (a DOCX file) as a template. 

Let's try to add a document, say an invoice, as one of the results of the order products process: 

# 1. Table of content

- [1. Table of content](#1-table-of-content)
- [2. Specify the information that should be in the document](#2-specify-the-information-that-should-be-in-the-document)
- [3. Create a DOCX template](#3-create-a-docx-template)
- [4. Adding formatting](#4-adding-formatting)
- [5. Tidy up and commit/sync your work](#5-tidy-up-and-commitsync-your-work)
- [6. Do it yourself](#6-do-it-yourself)
  - [6.1. Situation: You already have a process to Enlist in special courses](#61-situation-you-already-have-a-process-to-enlist-in-special-courses)
  - [6.2. Assignment: Create a list and detail for this and add a link](#62-assignment-create-a-list-and-detail-for-this-and-add-a-link)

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
 `parameters = "invoice information"`| This is the start of the specs that define the information that should be in the document. 
 ` buyer_name:   CUSTOMER.full_name,`| Every piece information in the document should have a name (also called a **key**) and a **value**. Left of the `:` is the name (in this example `buyer_name`) and to the right is the specification of the value (in this example `CUSTOMER.full_name`).
 ` lines:        "ordered products information"`| A piece of information can also be a list. When it is a list, we often use definition titles for that (as you have used previously).
 `for each L in ORDER.LINES:`| This specifies a list based on all `ORDER.LINES` (so all LINES of the one ORDER that this process has created). Each of these `ORDER.LINES` you called `L` so you can refer to it when you build op this list in the rest of this specification.
 `name:     L.PRODUCT.name,`| when building up the information inside this list, you can use the same **key** **value** trick we used earlier. In this example the **key** you called `name` and the value you specified as `L.PRODUCT.name` which is the `name` of the `PRODUCT` of this `L`.

3. Do a **GEARS: Generate**.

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

1. Create a MS Word document that looks a bit like this but leave out the parts that start with **<<** and end with **>>**. Those are merge fields and I'll explain how to add these in the next steps:
![](img/2022-10-20-14-23-08.png)

2. For every merge field:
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
`$date_ordered` | ditto
`@before-row#foreach($l in $lines)` | This is the start of a repetition. In this example `$lines` refers to the **key** `lines` from the `.sn` file. As this is a repetition, this **key** must contain a list. With the `$l` you create a reference to each item in this list, but one that can be used inside of this document. You can name it
`$l.name` | With this `l` you can access any **key** that you have specified in this list in the `.sn` file. In this example the **key** name. 
`$l.price` | ditto
`$l.quantity` | ditto
`$l.subtotal` | ditto
`@after-row#end` | each repetition ends with this merge field.
`$grand_total` | same as explained for `$buyer_name`

# 4. Adding formatting

TODO

# 5. Tidy up and commit/sync your work

Same as you did at the end of [](./03_Create_first_working_app.md) but in short:
1. Kill all tasks
2. Give your work a good commit message
3. Click the blue **Commit** button
4. Click the blue **Sync Changes** button. 

# 6. Do it yourself 

Let's expand an existing process to also produce a nice PDF document as proof that parents have enlisted students in special courses. 

## 6.1. Situation: You already have a process to Enlist in special courses

You should already have a process to enlist in special courses as yoou created in the assignment [](./05_Create_multiple_results.md).

## 6.2. Assignment: Create a list and detail for this and add a link

Go ahead and:
- Add a new result to this procesing, being an overview of the special courses that were enlisted during this process. 
- This document should contain:
  * the full name of the student
  * the date of enlisting
  * A table with a list of all special courses the student was enlisted in during this process.

Slightly more interesting expansion of this assignment: change it that this list is of **all** courses this student was enlisted in (so not just during this process).