# Preamble

This document presents all the functionalities provided by the API Extended Document.
This API is available on this [[server|http://rict.liris.cnrs.fr:9095/]].

***Note***: 
In the following, we consider that the default route is `http://rict.liris.cnrs.fr:9095`.
However if you do not want to use this server, you can run your own localhost server by following 
[these instructions](https://github.com/MEPP-team/UDV-server/blob/master/API_Extended_Document/INSTALL.md).
The routes presented in the following will remain valid.

# Available functionalities

## Extended Document functionalities

| Method | Route                                   | Description                | Needed parameters                |
| ------ | --------------------------------------- | -------------------------- | -------------------------------- |
| `POST` | [/addDocument](#adddocument)            | Creation of a new document | `title`, `subject`, description` |
| `GET`  | [/getDocument/`doc_id`](#getdocument)   | Get the document with the id value is `doc_id`|               |
| `GET`  | [/getDocuments](#getdocuments)          | Get all documents matching some criteria |                    |
| `POST` | [/editDocument/`doc_id`](#editdocument) | Edit the document with the the id `doc_id`|                   | 
| `GET`  | [/deleteDocument/`doc_id`](#deletedocument) | Delete the document with the id `doc_id` |                |
| `GET`  | [/uploadFile/`doc_id`](#uploadfile)     | Redirection to update file |                                  |
| `POST` | [/uploadFile/`doc_id`](#uploadfile)     | Update the file associated to the document `doc_id` |         |

## Guided Tour functionalities

| Method | Route                                                | Description               | Needed Parameters      |
| ------ | ---------------------------------------------------- | --------------------------| ---------------------- |
| `GET`  | [/addGuidedTour](#addguidedtour)                     | Creation of a guided tour | `name`, `description`  |
| `GET`  | [/getGuidedTour/`tour_id`](#getguidedtour)           | Get the guided tour with the id 'tour_id' |        |
| `GET`  | [/getGuidedTours](#getguidedtour)                    | Get the guided tours matching some criteria        | 
| `GET`  | [/addDocumentToGuidedTour](#adddocumenttoguidedtour) | Add a document to a guided tour | `doc_id`         |
| `POST` | [/editGuidedTourDocument/`tour_id`](#editguidedtourdocument)| Edit a document associated with `tour_id` |                                `doc_position` |
| `GET`  | [/deleteGuidedTour/`tour_id`](#deleteGuidedTour)     | Delete the tour with the id `tour_id` |            |

## HTTP Status Code

| Code    | Description                          |
| ------- | ------------------------------------ |
| **200** | Everything is fine                   |
| **204** | No result were found                 |
| **400** | At least one parameter is missing    |
| **404** | The ressource does not exist         |
| **405** | Method not allowed                   |
| **422** | SQL integrity error (not null, etc.) |
| **500** | An internal error happen             |

# Detailed functionalities

## addDocument

POST/GET

`/addDocument`

### Parameter

Any parameter can be added in the request, but only those who are effectively present
in the [document model]() will be taken into account.

*Go back to the [list](#extended-document-functionalities)*

## getDocument

GET

`/getDocument/{id of the document}`

### Parameter

| Field | Type | Description |
| --- | --- | --- |
| idDocument | Integer | Id of the document requested. |

Response (example):

```
{
    "idDocument": 40,
    "metadata": {
        "id": 40,
        "title": "Titre du document",
        "subject": "Sujet du document",
        "description": "Description du document",
        "refDate": "2018-05-18",
        "publicationDate": "2018-05-5",
        "type": "pdf",
        "link": "54d9d8f5d06ee6533f2591a6adf6c5e3.pdf",
        "originalName": "fichier.pdf"
    },
    "visualization": {
        "id": 36,
        "quaternionX": 1.2,
        "quaternionY": null,
        "quaternionZ": null,
        "quaternionW": null,
        "positionX": 2.5,
        "positionY": 2.3,
        "positionZ": null
    }
}
```

*Go back to the [list](#extended-document-functionalities)*

## getDocuments

GET

`/getDocuments`

### Parameters

| dateType (optional) | String | Specify the type of date used to filter the documents. (&#39;refDate&#39; or &#39;publicationDate&#39; for example) |
| --- | --- | --- |
| refDate1 (optional) | Date | Lower reference date formatted as &#39;YYYY-MM-DD&#39;. |
| refDate2 (optional) | Date | Upper reference date formatted as &#39;YYYY-MM-DD&#39;. |
| publicationDate1 (optional) | Date | Lower publication date formatted as &#39;YYYY-MM-DD&#39;. |
| publicationDate2 (optional) | Date | Upper publication date formatted as &#39;YYYY-MM-DD&#39;. |
| documentType (optional) | String | Specify the type of documents we want. |
| subject (optional) | String | Specify the subject of the documents we want. |
| keyword (optional) | String | Keyword that will be used to filter the documents. |
| Limit (optional) | Integer | Specify the number of documents that will be returned. |

### Success 200

| Type | Description |
| --- | --- |
| String | json string that contains information about all documents. If two date are provided, return the documents between them. If only the first date is provided, return all the documents with the same or a greater date. If only the second date is provided, return all the documents with the same or a lower date. |

Response (example):

```
[
    {
        "idDocument": 47,
        "metadata": {
            "id": 47,
            "title": "Document 1",
            "subject": "",
            "description": "",
            "refDate": "2018-05-18",
            "publicationDate": "2018-05-5",
            "type": "pdf",
            "link": "6f629ec80da1b0077b134626c8a9c415.pdf",
            "originalName": "document1.pdf"
        },
        "visualization": {
            "id": 43,
            "quaternionX": 1.2,
            "quaternionY": null,
            "quaternionZ": null,
            "quaternionW": null,
            "positionX": null,
            "positionY": 2.3,
            "positionZ": null
        }
    },
    {
        "idDocument": 48,
        "metadata": {
            "id": 48,
            "title": "Document 2",
            "subject": "",
            "description": "",
            "refDate": "2018-05-18",
            "publicationDate": "2018-05-5",
            "type": "pdf",
            "link": "7aea2b98f628c72f50661d672b05b987.pdf",
            "originalName": "document2.pdf"
        },
        "visualization": {
            "id": 44,
            "quaternionX": 1.2,
            "quaternionY": null,
            "quaternionZ": null,
            "quaternionW": null,
            "positionX": null,
            "positionY": 2.3,
            "positionZ": null
        }
    }
]
```

*Go back to the [list](#extended-document-functionalities)*

## editDocument

POST

`/editDocument/{id of the document}`

### Parameter

| Field | Type | Description |
| --- | --- | --- |
| idDocument | Integer | Id of the document to edit. |
| title | String | Title of the document. |
| subject | String | Subject of the document. |
| description | String | Description of the document. |
| refDate | String | Reference date of the document. |
| publicationDate | String | Publication date of the document. |
| type | String | Type of the document. |
| quaternionX | Double | X axis of the rotation of the document. |
| quaternionY | Double | Y axis of the rotation of the document. |
| quaternionZ | Double | Z axis of the rotation of the document. |
| quaternionW | Double | W axis of the rotation of the document. |
| positionX | Double | X axis of the coordinates of the document. |
| positionY | Double | Y axis of the coordinates of the document. |
| positionZ | Double | Z axis of the coordinates of the document. |

*Go back to the [list](#extended-document-functionalities)*

## deleteDocument

POST

`/deleteDocument/{id of the document}`

### Parameter

| Field | Type | Description |
| --- | --- | --- |
| idDocument | Integer | Id of the document to delete |

*Go back to the [list](#extended-document-functionalities)*

## uploadFile

POST

`/uploadFile/{id of the document}`

*Go back to the [list](#extended-document-functionalities)*


## addGuidedTour

GET

`/addGuidedTour`

*Go back to the [list](#guided-tour-functionalities)*


## getGuidedTour

GET

`/getGuidedTour/{id of the guided tour}`

*Go back to the [list](#guided-tour-functionalities)*


## getGuidedTours

GET

`/getGuidedTours/{id of the guided tour}`

*Go back to the [list](#guided-tour-functionalities)*


## addDocumentToGuidedTour

GET

`/addDocumentToGuidedTour`

*Go back to the [list](#guided-tour-functionalities)*

## editGuidedTourDocument

GET

`/editGuidedTourDocument/tour_id`

*Go back to the [list](#guided-tour-functionalities)*

## deleteGuidedTour

GET

`/deleteGuidedTour/tour_id`

*Go back to the [list](#guided-tour-functionalities)*
