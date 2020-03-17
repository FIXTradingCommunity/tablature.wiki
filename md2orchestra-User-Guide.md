## Objective

Orchestra is a FIX standard to exchange rules of engagement as actionable data. Its file format is controlled by an XML schema, and thus it is machine readable. Tools can use an Orchestra file automatically generate code, configurations, test cases, and so forth. However, business analysts would like to author a set of message definitions and workflows without getting involved in the intricacies of XML. FIX Trading Community is developing a set of tools for members, including an Orchestra editor called Orchid. However, users have requested an even easier process. 

The idea is this: *a user just edits a document that represents humanly readable rules of engagement*. Then a tool extracts information from the document and translates it into a machine-readable Orchestra file. This tool is called **md2orchestra**. It parses a text file in the markdown format and writes an Orchestra file containing message definitions and their elements.

A reference Orchestra file (e.g. from a FIX Extension Pack) can be provided to allow the omission of tag numbers or names where applicable. The tool will automatically look up missing values and populate the resulting Orchestra file accordingly. If a field is referenced in a message definition, the tool will copy the field definition to the resulting Orchestra file even if the md2orchestra user did not type it in.

## About markdown

Markdown is notation used in user forums, README files, and the like. The beauty of it is that a markdown file is completely humanly readable and writeable, unlike HTML or XML that use complex tag schemes. At the same time, markdown was designed to be renderable as a web page by tools.

There are numerous markdown editors with web preview. But with a little experience, a dedicated markdown editor becomes unnecessary because the format is so simple that any plain text editor will do.

Mostly, a markdown document is just plain text, but recognizes some marks for enrichment. There are only few features of markdown that you need to know in order to write rules of engagement and use md2orchestra:

* Paragraphs are separated by an extra line break.
* Headings begin with a hash mark "#" for each heading level.
* Words can be emphasized as by typing `*italic*` for *italic* or `**bold**` for **bold**.
* Tables are drawn with bars "|" to separate columns and one row of hyphens to set off the column headers. (You don't need to line up columns precisely, unless you want to.)

See this [cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for more.

## Writing Rules of Engagement

Here is how to write rules of engagement in markdown in a way that will be processed by **md2orchestra** to produce an Orchestra file. You may use a dedicated markdown editor or any plain text editor of your choice.
Conventionally, markdown files are saved with ".md" extension.

### ROE Overview
You should write an overview of your rules of engagement starting with heading level 1, as designated by a single "#".
The md2orchestra utility uses the top-level heading as the title of your Orchestra file, and it watches for the keyword "version" in the heading. If present, it will set the produced Orchestra file version to the word that follows the keyword, in this example "1.0".

You may follow the heading with any number of paragraphs that describe the rules of engagement. Recall that markdown separates paragraphs with an extra linefeed. The description may also include markdown lists.

```
# Rules of Engagement version 1.0

Order messages and their elements.
```

### Sections

Sections of your rules of engagement are identified by a heading at level 2 or lower starting with one of the following keywords: **Fields, Component, Group, Message,** or **Codeset**. Matching is case insensitive, but the keyword must be the first word in the heading.

Below each section heading, you may provide any number of paragraphs of explanation. The paragraphs may include markdown marks for emphasis, such as italic or bold. Markdown lists may also be included.

### Fields

Fields are defined in a markdown table as shown below. The md2orchestra program matches these required column headers: Name, Tag, Type, and these optional headers: Scenario, Values, and Documentation. (Heading matching allows you to present the columns in any order that you wish. Column heading match is case insensitive.)

* **Name** is the humanly readable name of a field (required if tag is missing or no reference file is used)
* **Tag** is the numeric ID of a FIX field (required if name is missing or no reference file is used)
* **Type** is either a FIX datatype such as int or String, or the name of a codeset that enumerates the valid values of a field. (required)
* **Scenario** is a use case name. For fields, different use cases of a field may link to different codesets. For example, PartyRole used in an ExecutionReport may have a richer set of values than is required in inbound orders. Scenario is not required; if not supplied, a default scenario is encoded in Orchestra.
* **Values** column can provide a list of valid values. Each value must be in the format `code = name`. Whitespace separates the codes from each other. Alternatively, a codeset can be named and provided as a separate table (see below).
* **Documentation** for a field will be embedded in the resulting Orchestra file.

It is not necessary to be fussy with alignment of markdown table columns but makes it more humanly readable if it is close to alignment. The rightmost "|" bar character in each row is not required; a line break will suffice.

```
## Fields

| Name         | Tag | Type         | Scenario | Values           | Documentation |
|--------------|----:|--------------|----------|------------------|---------------|
| Side         | 54  | Sides        | inbound  |                  | Side of order 
| OrdType      | 40  | char         | inbound  | 1=Market 2=Limit | Order type    
| MyUserDefined1 | 6234| UTCTimestamp |	       |                  | A timestamp   
```

In this example, codesets are defined in two different ways. For field Side (54), the type of the field is given as "Sides", the name of a codeset defined elsewhere. On the other hand, OrdType (40) has its codeset defined implicitly by listing valid values in the Values column. The resulting structures in Orchestra will be the same format—a field definition with reference to a codeset definition.

### Codeset

The advantage of defining a codeset separately is that it can be reused by any number of fields. For example, SecurityIDSource and LegSecurityIDSource can point to the same set of possible values. Also, by explicitly defining a codeset, you can document each code and give more details, as opposed to the Values short cut in a fields table.

Each codeset is introduced by providing a heading at level 2 or below. It must begin with the keyword "Codeset". The second word is interpreted as the name of the codeset. The name must be unique within the resulting Orchestra file, and it is best if you stick to FIX standard names (assuming your ROE is using FIX protocols). Thereafter are a couple of optional keys. One is the datatype of the codeset, following keyword "type". In the example below, the datatype of the codes is "char", short for character. Type should exactly match a FIX datatype. If you do not provide the type, md2orchestra will assume "char" by default, but newer codesets in FIX are generally defined as "int", short for integer.

The last key of a codeset is "scenario", a use case name. This allows a distinction between sets of codes used in different message scenarios. In this example, the scenario is "inbound". Potentially, a different set of codes is used for side in outbound messages. (In Orchestra, the default scenario name is "base". For simplicity, the tool does not require or output the default name.)

Additional words may be included in the heading, so long as the required ones are present, and the keyword and name are the first two words. 

As with other sections, any number of paragraphs may be provided between the heading and the table to explain the codeset.

```
## Codeset Sides type char scenario inbound

Side of an order

| Name     | Value | Documentation |
|----------|-------|---------------|
| Buy      | 1     |               |
| Sell     | 2     |               |
| Cross    | 8     | Cross (orders where counterparty is an exchange, valid for all messages *except* IOIs) |
| Opposite | C     | "Opposite" (for use with multileg instruments) |

```

### Components and Repeating Groups

A component block is a building block that may be reused in any number of message definitions. A component can contain fields, other components, and repeating groups.

You define a component first by providing heading that starts with the keyword "Component" followed by the name of a component. Optionally, this can be followed by "scenario" and a use case name. If scenario is not declared, a default will be used in the Orchestra file.

Any number of paragraphs of documentation can follow the heading.

Then create a table as shown below that lists the members of the component. Members may be fields, other components or repeating groups.

The required column headings are **Name, Tag**, and **Presence**, and one optional column named **Values**.

* Name is the humanly readable name of a member 
* Tag is the numeric ID of a FIX field
* Presence tells the disposition of the member within the component. Presence must be one of the following keywords:
    * Required—the member *must* be present
    * Optional—the member *may* be present
    * Constant—the field always has a constant value
    * Forbidden—the member *must not* be present
    * Ignored—the member *may* be present, but it is not validated
* Scenario is the scenario name of a member. The member scenario may or may not be the same as the component scenario name. (Not shown in this example.)
* Values is used for either a constant field (presence="constant") or as an implicit codeset. Codesets in a component table work the same as in a fields table, example shown above.

For fields, either name or tag or both may be provided. For nested components and repeating groups, the name is required. See the Messages example below for how to nest components and groups.
The presence keywords may be abbreviated, e.g. "req" for "required". If not declared, presence defaults to optional.

```
## Component Instrument scenario inbound

The `Instrument` component block contains all the fields commonly used to describe a security or instrument.

| Name             | Tag | Presence  | Values |
|------------------|----:|-----------|--------|
| SecurityID       | 48  | required  |        |
| SecurityIDSource | 22  | constant  | 8      |
```

A repeating group is defined the same way as a component, except that you use the keyword "Group", and you must include a NumInGroup field as the first member.

```
## Group Parties scenario inbound

The Parties component block is used to identify and convey information on the entities both central and peripheral to the financial transaction represented by the FIX message containing the `Parties` Block. 

| Name           | Tag | Presence  | Values |
|----------------|----:|-----------|--------|
| NoParties      | 453 |           |        | 
| PartyID        |     | req       |        | 
| PartyIDSource  |     | opt       |        |
| PartyRole      |     | req       | 1=ExecutingFirm 2=BrokerOfCredit
```

# Message

Message definitions are much like component definitions except that the heading begins with "Message".

To include a component block in a message, list the component by name and put "component" in the Tag column. The keyword may be shortened to "comp" or even "c". Similarly, a group may be included by putting "group" or shortened form into the Tag column.

```
## Message NewOrderSingle

The new order message type is used by institutions wishing to electronically submit securities and forex orders to a broker for execution.

| Name           | Tag | Presence | Scenario |
|----------------|----:|----------|----------|
| ClOrdID        | 11  | required |          |
| Account        |     |          |          |
| Instrument     | c   |          | inbound  |
| Side           |     | required | inbound  |
| Price          |     |          |          |
| StopPx         |     | required |          |
| OrderQtyData   | c   | required |          |
| OrdType        |     | required |          |
| MyUserDefined1 |     |          |          |
| MyUserDefined2 | 6235|          |	     |
| Parties        | g   |          | inbound  |
```
