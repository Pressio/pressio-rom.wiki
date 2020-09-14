## Building and creating documentation

# Commands 

- clone somewhere the `m.css` library: `git clone https://github.com/mosra/m.css.git`
- clone pressio, checkout `master` or some other branch  
- Do this: 
```bash
cd <where-you-cloned-m.css>/m.css/documentation
./doxygen.py <where-your-cloned-pressio>/docs/conf.py
open <where-your-cloned-pressio>/docs/html/index.html
``` 
- Edit the .md pages inside `<where-your-cloned-pressio>/docs/pages` and repeat second step above `./doxygen.py ...` 
- once done, commit the files in the subdirectories `<where-your-cloned-pressio>/docs/{html,xml,latex}` as well as those in `<where-your-cloned-pressio>/docs/pages`.

Inside the markdown, you can use these commands: 
- For writing math: 
```
@m_class{m-default}

@f[
    e^{i \pi} + 1 = 0 
@f]
```
- For writing code: 
```
@m_class{m-code-figure} @parblock
@code{.cpp}
// this is the code
printf("The answer to the universe and everything is %d.", 5*9);
@endcode
```





# A more detailed version of how we got here
The m.css documentation is highly dependent on Doxygen. That being said, we start by initializing doxygen on the main directory:

```
>> cd /path/to/pressio
>> doxygen -g 
```

This creates a default Doxyfile in the main directory. In that Doxfile, we need to make sure to specify the output_directory (which can be set to the pressio directory). If this is left blank, the m.css generator will not work. At this point, you can manually add the files and directories you want doxygen to document. This is done by listing those files and directories after the INPUT tag. You can also set the recursion to True so that you don’t have to list all the documents and directories. You can test to make sure doxygen will produce the documentation by running

```
>> doxygen Doxyfile
```

Which should produce a index.html under the `/path/to/pressio/html directory`. If you open that file up in the browser you will see the standard doxgyen webpage format. The next step will be to use the m.css style to improve this format. 

To compile in the m.css format, we will need a Python conf.py file and a Doxyfile-mcss file. The latter is a simple file that is a go between the Python configure file and the Doxyfile. It should look like this:

```
@INCLUDE                = Doxyfile
GENERATE_HTML           = YES
GENERATE_XML            = YES
XML_PROGRAMLISTING      = NO
```

The conf.py file is where you can change the format of the website (add or remove topics from the nav bar or plugins). An example is the following:

```
DOXYFILE = 'Doxyfile-mcss'
MAIN_PROJECT_URL: "Pressio"


LINKS_NAVBAR1 = [
    ("Introduction", 'pages', [
        ("<a href=\"md_pages_test1.html\">About</a>", ),
        ("<a href=\"md_pages_test2.html\">Introduction</a>",)
    ])
]
LINKS_NAVBAR2 = [
    ('Classes', 'annotated', []),
    ('Modules', 'modules', [])
]

PLUGINS = ['m.htmlsanity', 'm.math', 'm.code']

SHOW_UNDOCUMENTED = "YES"
```

See the m.css documentation for a simple overview of how to specify the nav bar mapping. Essentially, if you want to add a new drop down menu, you have to add a tuple to the LINKS_NAVBAR1 list, in the same format displayed in the conf.py file. In order to add pages, they must first be written in markdown. In this example, we put all the pages in the `/path/to/pressio/`pages folder. You must add this folder and/or documents to the Doxyfile INPUT tag. Doxygen will compile these markdown files and add them into the html directory with the md_pages_*.html format, where * is the name of the file in the pages folder. Make sure MARKDOWN_SUPPORT is set to YES as well.  

That’s basically it. Now, we cd into `/path/to/m.css/documentation` and run `./doxygen.py /path/to/pressio/conf.py.` This will run doxygen with the m.css style. Now, if you open up the html/index.html file you should see the new style. 
