Detects the language in which the documents are written.

## GET

Returns a template the client could fill in to send documents for sentence detection. e.g.

    {
    "collection": {
        "version": "1.0",
        "href": "http://127.0.0.1:8080/annotators/language_detector",
        "template": {
            "data": [
                {
                    "name": "text-title",
                    "prompt": "Text-title",
                    "value": "title of text"
                },
                {
                    "name": "text-content",
                    "prompt": "Text-content",
                    "value": "text content to be analyzed"
                },
                {
                    "name": "text-language",
                    "prompt": "Text-language",
                    "value": "language of the text: 'en', 'fr', 'de', or 'es'"
                },
                {
                    "name": "file-type",
                    "prompt": "File-type",
                    "value": "a mime type, e.g. 'application/msword', 'text/plain', 'application/gzip', etc."
                }
            ]
        }
    }
    }

## POST

Sends documents for language detection.

**Sending one document:**

    {
    "collection": {
        "version": "1.0",
        "href": "http://127.0.0.1:8080/annotators/language_detector",
        "template": {
            "data": [
                {
                    "name": "text-title",
                    "prompt": "Text-title",
                    "value": "a document to be detected for language"
                },
                {
                    "name": "text-content",
                    "prompt": "Text-content",
                    "value": "This is a document written in English that contains only one sentence."
                },
                {
                    "name": "text-language",
                    "prompt": "Text-language",
                    "value": ""
                },
                {
                    "name": "file-type",
                    "prompt": "File-type",
                    "value": ""
                }
            ]
        }
    }
    }

The response looks like:

    {
    "collection": {
        "version": "1.0",
        "href": "http://127.0.0.1:8080/annotators/language_detector",
        "items": [
            {
                "href": "http://127.0.0.1:8080/annotators/language_detectora%20document%20to%20be%20detected%20for%20language",
                "data": [
                    {
                        "name": "text-title",
                        "prompt": "Text-title",
                        "value": "a document to be detected for language"
                    },
                    {
                        "name": "AE-name",
                        "prompt": "AE-name",
                        "value": "Language Detector"
                    },
                    {
                        "name": "result-value",
                        "prompt": "Result-value",
                        "value": "en"
                    }
                ]
            }
        ]
    }
    }

The last `value` property tells that the document is written in **English (en)**. 

**Sending multiple documents:**

Multiple documents can be sent with the template for language detection in a single request. However, the documents need to be wrapped in a package with archiving tools like Zip or Tar. Furthermore, the documents can be in formats other than plain text, such as PDF and MS word. 
