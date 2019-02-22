Below is the filesystem layout for an fake application, some descriptions, and lastly how it maps into a JSON document suitable to `PUT` as a `_design/doc` in CouchDB or Cloudant.

    myapp/
      _attachments/
        images/
          logo.png
      _docs/
        sample.json
        doc_needing_encoding/
          _id (the ID for the document as text on the first line of this file)
          title (same as ID, just for the title field. Repeat pattern as needed)
          content.html (HTML content that will be encoded when it's added to the JSON doc)
      lists/
        xml.js
      rewrites.js
      shows/
        preview.js
        xml.js
      updates/
        in-place.js
      views/
        foobar/
          map.js
          reduce.js
      validate_doc_update.js

The ``_attachments`` folder will turn each file into an attachment on the resulting Design Document. The attachments will be named based on their file path (ex: "image/logo.png").

The contents of the ``_docs`` folder are turned into actual JSON documents in CouchDB. The contents of the .json files will be input exactly as they are in the file. The name of the document with be either the file name or the ``_id`` field from the JSON object in that file.

Folders under ``_docs`` will be turned into documents with each file in the folder being a key/value pair in the resulting JSON document. HTML and XML files (and maybe others?) will be JSON encoded before being added to the JSON document. An ``_id`` file will be used (if present) as the ID of the new document. Otherwise the folder name will become the ID.

The rest of the folder structure above will become this JSON Design Document

    {
      "_id" : "_design/myapp",
      "_attachments": {
        "images/logo.png": {
          "content_type": "image/png","revpos":1,"digest":"md5-GDPL+eLwE7kzEDWY7X4KdQ==","length":886,"stub":true
        }
      },
      "lists": {
        "xml": "function..."
      },
      "rewrites": "function...",
      "shows": {
        "preview": "function...",
        "xml": "function..."
      }
      "updates": {
        "in-place": "function..."
      },
      "views": {
        "foobar": {
          "map": "function...",
          "reduce": "function..."
        }
      },
      "validate_doc_update": "function...",
    }

### Systems support this format:

* [couchapp](http://github.com/couchapp/couchapp/) (of course).
* [erica](http://github.com/benoitc/erica/)
* [node.couchapp.js](http://github.com/mikeal/node.couchapp.js/) can also support the format if the app.js is setup properly via couchapp.loadFiles() for each key.
* [kan.so](http://kan.so/) can if you use the [traditional-couchapp](http://kan.so/docs/Kanso_for_developers_using_the_python_couchapp_tool) dependency.
* [couchdb-push](https://github.com/jo/couchdb-push) with the exception of the `_docs` special handling.
* [putdoc](https://github.com/natevw/putdoc) does include `_docs` and `.couchappignore` features