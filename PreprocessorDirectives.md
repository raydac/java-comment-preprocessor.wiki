**Keep in mind that development of the preprocessor started under Windows and in 2002 so that some approaches may look bizarre and non-modern at all**

#Preprocessor directives#

Every directive of the preprocessor is placed in commented line
```
//#directive
```
by default you can't have whitespace between directive and comment char but you can enable it by special option and in the case such directive will be processed
```
//  #directive
```

The Preprocessor is two-pass one so that there are directives working only during the first pass and only during the second pass
- **//#local** make local definition which is visilble only in the current file context (2th pass)
```
     //#local VAR="hello"
```
- **//#ifdefined** checks existence of variable in the current context, it starts **//#ifdefined..//#else..//#endif** control structure (2th pass)
```
     //#ifdefined VAR
      the block printed if VAR is defined
     //#else
      the block printed if VAR is non-defined
     //#endif
```
- **//#ifndef** works like **//#ifdefined** but active if variable is not defined (2th pass)
```
     //#ifndef VAR
      the block printed if VAR is non-defined
     //#else
      the block printed if VAR is defined
     //#endif
```
- **//#ifdef** the short variant of **//#ifdefined** (2th pass)
```
     //#ifdef VAR
      the block printed if VAR is defined
     //#else
      the block printed if VAR is non-defined
     //#endif
```
- **//#if** check flag and start **//#if..//#else..//#endif** construction (2th pass)
```
     //#if VAR=="hello"
      the block printed if VAR equals to string "hello"
     //#else
      the block printed if VAR doesn't contain string "hello"
     //#endif
```
- **//#else** invert condition result for **//#if..//#endif** control structure (2th pass)
```
     //#if VAR=="hello"
      the block printed if VAR equals to string "hello"
     //#else
      the block printed if VAR doesn't contain string "hello"
     //#endif
```
- **//#endif** end of **//#if...//#endif** control structure (2th pass)
```
     //#if VAR=="hello"
      the block printed if VAR equals to string "hello"
     //#else
      the block printed if VAR doesn't contain string "hello"
     //#endif
```
-  **//#while** start **//#while..//#end** loop structure (2th pass)
```
     //#while VAR<10
      the block will be printed if VAR less than 10
     //#end
```
- **//#break** break the current **//#while...//#end** loop (2th pass)
```
     //#while true
      the block will be printed
     //#break
      the block will not be printed for break
     //#end
      the block will be printed just after break
```
- **//#continue** jump to current active **//#while** (2th pass)
```
     //#while VAR<10
      the block will be printed every loop iteration
     //#continue
      the block will not be printed at all because continue makes jump to start
     //#end
```
- **//#end** end of **//#while...//#end** loop, do jump to the loop start (2th pass)
```
     //#while VAR<10
      the block will be printed if VAR less than 10
     //#end
```
- **//#exitif** return to previous one in include stack if flag is true (2th pass)
```
     //#exitif true
      the block will not be printed because exitif has true condition and preprocessing of the current file will be stopped
```
- **//#exit** return to previous one in include stack (2th pass)
```
     //#exit
      the block will not be printed because preprocessing of the current file will be stopped
```
- **//#outdir** change result file folder (works like change 'jcp.dst.dir') (2th pass)
```
     //#outdir "/testfolder"
      the output folder for the result file will be changed to /testfolder inside destination folder
```
- **//#outname** change result file name (works like change 'jcp.dst.name') (2th pass)
```
     //#outname "foo.txt"
      the output name for the result file will be changed to foo.txt
```
- **//#+** turn on text output (2th pass)
```
     //#-
      the block will be hidden in output
     //#+
      the block will be printed
```
- **//#-** turn off text output (2th pass)
```
     //#-
      the block will be hidden in output
     //#+
      the block will be printed
```
- **//#//** comment the next line (just after the directive) (2th pass)
```
     //#//
     the line will be commented in output
     the line will not be commented
```
- **//#definel** define local(!) variable as true (by default) or initialize it by expression result (if presented) (2th pass)
```
     //#definel LOCALVAR
     a local variable LOCALVAR with TRUE content is available here
     //#definel LOCALVAR 10+23
     a local variable LOCALVAR with number 33 as content is available here
```
- **//#define** define global(!) variable as true (by default) or initialize it by expression result (if presented) (2th pass)
```
     //#define GLOBALVAR
     a global variable GLOBALVAR with TRUE content is available here
     //#define GLOBALVAR 10+23
     a global variable GLOBALVAR with number 33 as content is available here
```
- **//#undef** undefine either local or global variable if it is defined (2th pass)
```
     //#define GLOBALVAR
     the GLOBALVAR variable is presented here
     //#undef GLOBALVAR
     there is no more any GLOBALVAR variable in context
```
- **//#flush** flush text buffers to disk and clear the buffers (2th pass)
```
     //#flush
     all inside buffered preprocessing text data has been saved as a file and all buffers are clear
```
- **//#include** include file and preprocess in the current file context (2th pass)
```
     //#definel index 1
     //#include "somefile"+index+".txt"
     the line above will be replaced by preprocessed text from file somefile1.txt 
```
- **//#action** call preprocessor user extension, arguments are comma separated (2th pass)
```
     //#action 1,2,3
     the line above will send action notification to user preprocessor extension with arguments 1,2,3
```
- **//#postfix** turn on(+) or turn off(-) writing into result file postfix (2th pass)
```
     //#postfix+
     the text will be printed into the bottom section of result text file
     //#postfix-
     the text will be printed in the normal section of result text file, over of the bottom section
```
- **//#prefix** turn on(+) or turn off(-) writing into result file prefix (2th pass)
```
     //#prefix+
     the text will be printed into the top section of result text file
     //#prefix-
     the text will be printed in the normal section of result text file, under of the top section
```
- **//#global** define global variable (1st pass)
```
     //#global VAR=10+33
     the VAR will be defined during the first (!) pass and will be visible in all files on start of the second pass 
```
- **//#_if** starts **//#_if..//#_endif** control construction (1st pass)
```
     //#global FLAG=true
     //#_if FLAG
      //#global SOMEVALUE=10
     //#else
      //#global SOMEVALUE="test"
     //#_endif
     SOMEVALUE will be defined during the first pass(!)
```
- **//#_else** invert condition result for **//#_if..//#_endif** control construction (1st pass)
```
     //#global FLAG=true
     //#_if FLAG
      //#global SOMEVALUE=10
     //#else
      //#global SOMEVALUE="test"
     //#_endif
     SOMEVALUE will be defined during the first pass(!)
```
- **//#_endif** end **//#_if..//#_endif** control construction (1st pass)
```
     //#global FLAG=true
     //#_if FLAG
      //#global SOMEVALUE=10
     //#else
      //#global SOMEVALUE="test"
     //#_endif
     SOMEVALUE will be defined during the first pass(!)
```
- **//#excludeif** exclude file from preprocessing if flag is true (1st pass)
```
     //#_if FLAG
      //#excludeif SOMEVALUE=="test"
     //#_endif
     the current file will be excluded from the second pass and output if FLAG is true and SOMEVALUE equals "test"
```
- **//#error** throw fatal preprocessor exception with message and stop work (2th pass)
```
     //#error "Some terrible error in "+VALUE
     the expression result will be printed as message and stack-trace will be shown, preprocessing will be canceled  
```
- **//#warning** log warning message (2th pass)
```
     //#warning "Warning! variable VAR="+VAR
     the expression result will be shown as message with stack trace but preprocessing will not be stopped
```
- **//#echo** (former **//#assert**) macroses will be replaced in the text tail and the result will be out as info (2th pass)
```
     //#echo Value of VAR is /*$VAR$*/
     the macroses will be replaced and the text tail will be printed as info message
```
- **//#msg** string tail macroses will be replaced and message will be printed as info (2th pass)
```
     //#msg "Hello"+" world"
     the result of the expression will be printed as info
```
- **//#noautoflush** disable autoflush for text buffers in the end of file processing (2th pass)
```
     //#noautoflush
     saving of result text buffers after file preprocessing completion has been disabled, the result will not be saved automatically
```
- **//#abort** abort preprocessing and show the line tail as message (allows macroses) (2th pass)
```
     //#abort Abort the mission because we have terrible state of /*$CPU$*/
     preprocessing will be stopped with message but it will not be recognized as error situation
```
#Special directives for string manipulations#
-  **`/*$...$*/`** macros which will be replaced in preprocessing text by the result of excpression processing
```
     //#local VALUE="Hello World"
     System.out.println("/*$VALUE$*/");// result will be System.out.println("Hello World");
```
- **//$** replace macroses in following text and out result
```
     //#local VAR="hello"
     //$ var contains /*$VAR$*/
     the output file fill have only " var contains hello"
```
- **//$$** works like //$ but without macros replacement
```
     //#local VAR="hello"
     //$$ var contains /*$VAR$*/
     the output file fill have only " var contains /*$VAR$*/"
```
- **`/*-*/`** discard the following text tail
```
     we need the part of text/*-*/and do not need the part
     only "we need the part of text" will be printed in result
```
#Operators#
- **==** equal to
- **>** greater than
- **>=** greater than or equal to
- **<** less than
- **<=** less than or equal to
- **!=** not equal to
- **+** additive operator (also used for string concatenation)
- **-** subtraction operator
- **`*`** multiplication operator
- **/** division operator
- **%** remainder operator
- **!** logical complement operator and unary bitwise complement
- **&&** conditional-AND and bitwise-AND
- **||** conditional-OR and bitwise inclusive OR
- **^** conditional-XOR and bitwise exclusive OR

#Functions#
- **abs** get absolute value of numeric value abs (INT) | ANY abs (FLOAT)?
- **binfile** convert binary file into string, STR binfile(STR,STR), it supports generation of strings in BASE64 format and format of java byte array, the second argument allows to select format "base64"|"base64s"|"byte[]"|"byte[]s"
- **round** round float value to nearest integer round (FLOAT) | INT round (INT)?
- **str2int** convert string into integet number str2int (STR)?
- **str2web** escape string for HTML3 str2web (STR)?
- **str2csv** escape string for Comma Separated Values str2csv (STR)?
- **str2js** escape string for EcmaScript?/JavaScript? str2js (STR)?
- **str2json** escape string for JSON str2json (STR)?
- **str2xml** escape string for XML 1.0 str2xml (STR)?
- **str2java** escapes a string to be compatible with java str2java (STR,BOOL)?
- **strlen** get string length strlen (STR)?
- **issubstr** check that substring presented in string (case insensitive) issubstr (STR,STR)?
- **evalfile** load and preprocess file and return text result as string evalfile (STR)?
- **xml_get** get element from element list by its index (first 0) `xml_get` (STR,INT)?
- **xml_size** get element list size `xml_size` (STR)?
- **xml_attr** get named attribute from element, nonexisting attribute returns empty string `xml_attr` (STR,STR)?
- **xml_root** get the document root element `xml_root` (STR)?
- **xml_name** get element name (tag) `xml_name` (STR)?
- **xml_list** get element list by element tag `xml_list` (STR,STR)?
- **xml_text** get element text content, text of children also included `xml_text` (STR)?
- **xml_open** open XML file and parse as DOM `xml_open` (STR)?
- **xml_xlist** get element list for XPath `xml_xlist` (STR,STR)?
- **xml_xelement** get element for XPath `xml_`xelement` (STR,STR)?

#Data types#
- BOOLEAN: true,false
- INTEGER: 2374,0x56FE (signed 64 bit)
- STRING : "Hello World!" (or $Hello World!$ for the command string)
- FLOAT : 0.745 (signed 32 bit)

#Special predefined variables#
- jcp.version The Preprocessor version
- jcp.src.path Full path to the current preprocessing file, read only
- `__file__` The Synonym for 'jcp.dst.path', read only
- jcp.src.dir The Current preprocessing file folder, read only
- ` __filefolder__` The Synonym for 'jcp.src.dir', read only
- jcp.src.name The Current preprocessing file name, read only
- `__filename__` The Synonym for 'jcp.src.name', read only
- `__line__` The Current preprocessing line number in the current source file, read only
- jcp.dst.path The Full Destination File path for the preprocessing file, read only
- jcp.dst.dir The Destination File path for the preprocessing file, read only
- jcp.dst.name The Destination File name for the preprocessing file, allowed for reading and writing
- `__time__` The Current time
- `__date__` The Current date
- `__timestamp__` The Timestamp of the current source file