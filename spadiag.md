sequenceDiagram
    participant browser
    participant server

    Note right of browser: The browser detects the submit event, prevents default form submission, and adds the new note to the list locally
    
    Note right of browser: The browser re-renders the note list on the page

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: {"message":"note created"}
    deactivate server
    
    Note right of browser: The browser logs the response to the console (no reload happens)