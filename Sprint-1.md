In order to achieve the requierements of the first Sprint we need to implement the CRUD operations.

# Create Note:

* Interface: Provide a UI where users can input text, lists, and upload pictures.
* Method: Upon user submission, capture the input data (text, lists, pictures) and send it to the backend.
* Backend: Implement a backend service that receives the data, creates a new note entry in the database, and stores the text, lists, and pictures associated with the note.

# Edit Note:

* Interface: Allow users to select a note they want to edit and provide an interface similar to the create note interface, but pre-filled with the existing content.
* Method: Upon user submission, send the edited content to the backend along with the identifier of the note being edited.
* Backend: Update the corresponding note entry in the database with the new content.

# Delete Note:

* Interface: Provide a way for users to select and delete notes.
* Method: Upon user confirmation, send a request to the backend to delete the specified note.
* Backend: Delete the corresponding note entry from the database.

# Share Note:

* Interface: Implement a sharing mechanism such as generating a unique URL for each note.
* Method: Provide options in the UI for users to share notes via email, social media, or by copying the generated URL.
* Backend: Generate a unique URL for each note and store it in the database. Handle requests to these URLs by retrieving the corresponding note data and rendering it for viewing.

# Handling Text, Lists, and Pictures:

* Interface: Provide editors for text input, list creation, and picture upload.
* Method: Implement rich text editing components for text input and list creation. Allow users to upload pictures either by direct upload or by providing a URL.
* Backend: Store text, lists, and pictures in the database, either directly as part of the note entry or as separate entities with references to the corresponding note.

# Data Storage and Retrieval:

Use a database system to store note data efficiently.

# Models:

### content:
![image](https://github.com/David-informatica/DSW-Laboratory-Assignment/assets/115485888/9ab8940b-a2ed-44af-871b-6a380b5b6394)

### Navigation
![image](https://github.com/David-informatica/DSW-Laboratory-Assignment/assets/115485888/a40dadef-909f-49ec-9d2b-342f5cab71c6)


### Presentation
![image](https://github.com/David-informatica/DSW-Laboratory-Assignment/assets/115485888/17802845-9a22-4c46-ae53-f7f45109ab42)
