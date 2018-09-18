
Summary
It’s generally easier to make content accessible if you publish it directly online as HTML, but this isn’t always possible. This guidance will help you to create and update existing PDF documents and some other common documents to make them accessible. It will give you information to convert other common document format types to an accessible PDF format.
How people access your documents
Visual information should be accessible to all your users, so think about those who might not be accessing your content in a way that you are familiar with.

Accessibility is important to consider because people with different types of disabilities use a range of assistive technologies to access your content.

Check that your content is accessible to a broad range of people by testing the content with the tools available to your team, through user testing if it’s a new service or large transformation project and by implementing good accessibility awareness across teams producing digital products, services and content.

Resources are available which will help you to find out more about some of the common barriers disabled people experience when trying to access online documents. We hope the information we share in this document will help you to remove those barriers.
Making documents accessible from the start
There are simple steps you can take to engage with disabled users when you begin working on a new document, or converting an existing document to a PDF. Providing content online as HTML is a really good idea as it is easier to make the content accessible, helping you to reach a wider audience who may be using assistive technology.

Here are things you can do to improve document accessibility:
Use sans serif type (for example Arial or Helvetica fonts), and avoid using small text as a lot of people may not be able to see it
Left aligned text is easier to read in single column content, justified text can work well in content containing multiple columns, but must be tested properly before publication
A good balance of white space can help some people - cluttering the page reduces readability, but too much blank space can be a problem for those using screen readers
Avoid over use of capitalised, underlined (except for link text) or italicised text in large blocks, consider bold for emphasis
Links should use full text (like in a footnote or endnote) as users may only have access to a printed version
Use plain language avoiding complex words and jargon
Keep sentences and paragraphs short
Use headings in the correct H1, H2 and H3 structure and lists to break up large sections of content
Front load your content - provide a summary at the start
Expand abbreviations and acronyms the first time you use them
Explain technical terms if you must use them
Avoid complex tables as these are difficult for all users to navigate
Creating accessible documents and converting documents
To meet the regulations there are a few things to look at before you start to create new documents.

Many documents are created in a word, InDesign or other formats before they are converted to PDF for upload. PDF documents use tags for structure and metadata for other accessibility functions. 

Software like Word and Open Office will allow you save or export your document as PDF. You still need to check the PDF to make sure that it is accessible after conversion from the source document.

Adobe Acrobat, Acrobats PDF maker plugin for Microsoft office and Adobe InDesign allow you to include tagging in your converted PDF document. Some more recent versions of Microsoft Office may automatically tag documents converted to PDFf, but you should check this after the document has been converted.

It’s critical to make sure that the layout of the document appears correctly so that screen readers users are not presented with information in the wrong order.

Here are some common tools used to check accessibility of PDF documents:

Pac 3 - This is a more advanced accessibility document checker, Probably better suited to those who have a lot of previous experience working with PDF documents. It focuses more on PDF UA which doesn’t necessarily cover all areas needed to meet the regulations.

Acrobat Pro - Offers remediation tools to fix accessibility in PDFs or add accessibility to new PDF documents. This is an application commonly used by many people creating accessible PDF documents for publication.

CommonLook - This is a plugin for Acrobat which provides a range of tools for PDF remediation. It allows you to add tags to different sections of your PDF. Table of contents can be tagged correctly. You can remove empty tags from documents, and tag tables correctly for screen reader users, or users who use a keyboard to tab through the document.
Checking the accessibility of your PDF documents
It’s important to make sure that any changes you have made to a PDF document work as expected. It’s best to check the document before you upload it. There are a number of ways to test the accessibility. 

Adobe Reader can be used to check that people who are blind or partially sighted can read your documents. 

Adobe Reader 9 - Click accessibility in the document menu
Adobe Reader X - Select ‘quick check’ in the accessibility option in the edit menu

You can save the file in text format and then check that the reading order of the content makes sense when you open the text file. 

If you can’t access the source document you may only be able to fix the tagging in the PDF document. Protected PDF documents are normally accessible, but it’s important to check this before you publish. 

You should make sure the button labelled ‘enable text access for screen reader devices for the visually impaired’ in the security section of Acrobat Pro is ticked.

You could try using the PDF conversion and checking tools listed earlier in this document to fix any formatting issues with the PDF.
Physically testing the PDF document
Keyboard access to the document
You can check the document is tagged correctly by tabbing through it as so users who can’t use a mouse will move through your document like this.
Screen readers
Using a screen reader to test the accessibility of your document is good practice. The NVDA screen reader for PC is better to test with as it’s more developed the Voiceover for MAC, but if you have no other alternative Voiceover can be used to test the document.
Use NVDA (PC)
Non Visual Desktop Access (NVDA) is a free open source screen reader for Windows. It can be installed to the desktop or run from a USB thumb drive.
With NVDA running, open the PDF and use the following commands to check the PDF:
from the top of the PDF (with the numlock off), use Numpad 0 + Numpad 2 to read the PDF from top to bottom and check the reading order
use the tab key to move through the PDF and check the tab order
use the h key to move through the PDF and check the heading structure
use the g key to move through the PDF and check for text descriptions

These commands will also work with the Jaws screen reader from Freedom Scientific.
Use VoiceOver (Mac)
All Apple Macs have VoiceOver built in. Turn VoiceOver on (or off again) using Command + f5. With VoiceOver running open the PDF and use the following commands to check the PDF:
from the top of the PDF use a double finger down swipe, or ‘Control + Option + a’ to read the PDF from top to bottom and check the reading order
use the tab key (repeatedly) to move through the PDF and check the tab order.

VoiceOver does not provide shortcut keys for navigating by headings or graphics
Accessibility of other documents
Spreadsheets - generally accessible to screen reader users, however getting an overview of a large spreadsheet can be difficult for someone using a screen reader or magnification software.

Sheets should have a meaningful name
Row and columns should have clear titles
Don’t leave large sections of blank cells
If the document has more than one sheet make this clear
Graphs are not accessible to blind people unless they are labelled correctly
Colour should never be used as the only identifying character of data 
When cells are protected a screen reader user can’t navigate them
To add additional info on particular cells you should use a tooltip or comment

The Accessible Digital Office Document Project gives more detailed information on improving accessibility of spreadsheets.
Accessible documents checklist
Required to meet regulations (WCAG 2.1 AA)
If you answer ‘No’ to any of the following your document will be failing the requirements of the regulations

Requirement
WCAG
Success
Criteria
N/A, Yes, No
Does all non-text content, like images and charts, have an appropriate text equivalent?
This ensures that information conveyed by non-text content is available to people who cannot see it, like screen reader users.
1.1.1


Are all content structures like headings, lists, tables and links that are communicated visually, implemented so that the structure is communicated in ways that assistive technologies can understand? 
This ensures that content structures are available to screen reader, screen magnifier and speech recognition tool users.
1.3.1


Is the meaning of the content preserved when the content is read out by text to speech software?
This ensures that information is understood by screen reader and literacy software users.
1.3.2


Do instructions not only depend on sensory characteristics like shape, size, colour, or location? 
This ensures that instructions can be understood by users who are unable to see or recognise information communicated using sensory characteristics.
1.3.3


Is colour never used as the only way to communicate information?
This ensures that people who are unable to see colours, and people who have difficulty distinguishing different colours, can still understand all information.
1.4.1


Does all text have a contrast ratio of at least 4.5:1 against its background colour?
This makes content easier for everyone to read, but especially partially sighted people.
1.4.3


Are images of text avoided where possible?
Text in an image cannot be resized, and it deteriorates in quality when magnified. Avoiding images of text means that everyone is able to read and access information presented as text.
1.4.5


Does the document have a title that describes its topic or purpose?


2.4.2




Is the purpose of every link clear from its link text?
This ensures that screen reader users can easily understand the purpose of links and makes it easier for sighted users and users with memory issues to scan and understand links.
2.4.4


Do headings indicate the topic or purpose of the content in that section of the page? 
This ensures people with reading difficulties can understand the purpose of content, and that screen reader users can easily navigate to relevant sections of content on the page.
2.4.6


Is the language of the document set to the appropriate language?
This makes sure that screen readers automatically use the correct speech libraries for accent and pronunciation.
3.1.1


Is the language in all passages, phrases, or words that differs from the language of the surrounding text set to the appropriate language?
This ensures that screen readers switch to the appropriate accent and pronunciation for that language.
3.1.2







Further best practice
The following are not a legal requirement but will ensure that more people can access the information in your document.

Best practice
N/A, Yes, No
Has a readable font been used?


Is all text at least 12px?


Is text is left aligned
Justified text is more difficult to read, and can be a barrier for people with dyslexia


Is the language used simple, succinct and easy to understand?


Are jargon and abbreviations avoided where possible and explained if used?


Are long paragraphs and long sentences avoided (no more than around 25 words)?


Are headings and lists used to break up content?


Is there a logical and hierarchical heading structure








