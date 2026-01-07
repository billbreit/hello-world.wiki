Note: Markdown text escaped with four spaces



    ## MarkDown Test
## MarkDown Test

    <https://www.markdownguide.org/cheat-sheet/>
<https://www.markdownguide.org/cheat-sheet/>

    # header1
# header1

    ## header2
## header2

    ### header3
### header3

### Links

    [My Site](http:www.semantastic.com)
[My Site](http:www.semantastic.com)

    [[My Internal Link|internal-ref]]
[[My Internal Link|internal-ref]]

    [[GitHub]]
[[GitHub]] 

    <https://github.com/>
<https://github.com/>

Insert Image

### Tables


    | Tables        | Are           | Cool  |
    | ------------- |:-------------:| -----:|
    | col 3 is      | right-aligned | $1600 |
    | col 2 is      | centered      |   $12 |
    | zebra stripes | are neat      |    $1 |


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

### Text

    **Bold**
**Bold**

    _Italics_
_Italics_

### Code

    ```python
     s = "Python syntax highlighting"
     print s
    ```

```python
s = "Python syntax highlighting"
print s
```

Indent 4 spaces

    class HTTPRequest:

        def __init__(self):
            pass
    
        def read_form_data(self):
            size = int(self.headers[b"Content-Length"])
            data = yield from self.reader.readexactly(size)
            form = parse_qs(data.decode())
            self.form = form

        def parse_qs(self):
            form = parse_qs(self.qs)
            self.form = formlass HTTPRequest:


### Lists

    * Item 1 indented with 4 ( escaped  )

* Item 1
* Item 2
  * Item 2 1/2, indented 2 with leading *
* Item 3

    - Item1, indented with 4 ( escaped ? ) with leading -, same as *

- Item 1
- Item 2
  - Item 2B, indent 2 leading -, same as *
- Item 3

    1. Item 1

1. Item 1
1. Item 2
1. Item 3

### Blockquote

     Right arrow > Blockquote
> Blockquote

Horizontal Rule

    ***
    -----

***
-----