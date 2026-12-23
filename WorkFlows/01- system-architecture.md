# Overall System Architecture

This diagram illustrates how the frontend, backend, API,
database and external payment service communicate.

```mermaid
flowchart TD
    Browser["Browser"]
    React["React/Vite UI"]
    Axios["Axios client"]
    Express["Express server"]
    Mongo[("MongoDB")]

    Browser --> React
    React --> Axios
    Axios --> Express
    Express --> Mongo
```
