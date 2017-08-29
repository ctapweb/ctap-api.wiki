Detects the language in which the documents are written.

## GET

Returns a template the client could fill in to send documents for sentence detection. e.g.

>{
>    "collection": {
>        "version": "1.0",
>        "href": "http://127.0.0.1:8080/annotators/language_detector",
>        "template": {
>            "data": [
>                {
>                    "name": "text-title",
>                    "prompt": "Text-title",
>                    "value": "title of text"
>                },
>                {
>                    "name": "text-content",
>                    "prompt": "Text-content",
>                    "value": "text content to be analyzed"
>                },
>                {
>                    "name": "text-language",
>                    "prompt": "Text-language",
>                    "value": "language of the text: 'en', 'fr', 'de', or 'es'"
>                },
>                {
>                    "name": "file-type",
>                    "prompt": "File-type",
>                    "value": "a mime type, e.g. 'application/msword', 'text/plain', 'application/gzip', etc."
>                }
>            ]
>        }
>    }
>    }

