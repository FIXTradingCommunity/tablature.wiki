## Overview

Orchestra is a FIX standard to exchange rules of engagement as actionable data. Its file format is controlled by an XML schema, and thus it is machine readable. Tools can use an Orchestra file automatically generate code, configurations, test cases, and so forth. However, business analysts would like to author a set of message definitions and workflows without getting involved in the intricacies of XML. FIX Trading Community is developing a set of tools for members, including an Orchestra editor called Orchid. However, users have requested an even easier process. 

The idea is this: *a user just edits a document that represents humanly readable rules of engagement*. Then a tool extracts information from the document and translates it into a machine-readable Orchestra file. This tool is called **md2orchestra**. It parses a text file in the markdown format and writes an Orchestra file containing message definitions and their elements.

A reference Orchestra file (e.g. from a FIX Extension Pack) can be provided to allow the omission of tag numbers or names where applicable. The tool will automatically look up missing values and populate the resulting Orchestra file accordingly. If a field is referenced in a message definition, the tool will copy the field definition to the resulting Orchestra file even if the md2orchestra user did not type it in.

Development of rules of engagement is commonly an iterative process. A second tool called **orchestra2md** supports a roundtrip between text and Orchestra. It extracts information from an existing Orchestra file and writes it out as a markdown document. In fact, an easy way to start the cycle is to use a published Orchestra file representing the latest FIX standard and use orchestra2md to create an initial markdown file. Then delete material not needed for your rules and engagement--erasing is easier than typing from scratch. Then edit what changed, and use md2orchestra to create the first draft of your Orchestra file.

We call the collection of these tools **Tablature**. 
