# header1
## header2
### header3

[My Site](http:www.semantastic.com)

[[My Internal Link|internal-ref]]

[GitHub] 

<https://github.com/>

Insert Image

**Bold**

_Italics_

`Python Code`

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

    def __init__(self):
        pass

    def read_form_data(self):
        size = int(self.headers[b"Content-Length"])
        data = yield from self.reader.readexactly(size)
        form = parse_qs(data.decode())
        self.form = form

    def parse_qs(self):
        form = parse_qs(self.qs)
        self.form = form

* Item 1
* Item 2
* Item 3

1. Item 1
1. Item 2
1. Item 3

> Blockquote

Horizontal Rule
***
-----
