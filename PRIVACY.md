# Tandoor Recipes on TOS privacy policy

The NAS administrator operates Tandoor. It stores account identifiers and password hashes, recipes, household spaces, shopping lists, meal plans, food and nutrition information, images, and service logs. It uses these records to authenticate users, store recipes and provide collaboration and sharing. Tandoor stores records in PostgreSQL on the NAS and writes uploaded media to TOS application data. People with recipe sharing links or direct media URLs may be able to access the associated content.

Entering recipes manually stores them locally. Importing from a URL contacts the chosen website. Optional email, external file storage, AI recipe import, online food data, and authentication integrations send necessary content or identifiers to their configured providers. GitHub Container Registry and Docker Hub receive ordinary connection metadata when the NAS downloads container images.

Users can review, export, edit or remove their recipes and lists through the application. Data remains until deleted, subject to backup retention. Contact the NAS administrator to manage account removal, media, logs or backup copies. Use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-tandoor-recipes/issues) for package issues.

The package keeps the database on an internal Docker network, generates separate keys for the database and web application, and runs the web service without root privileges. Protect the application data and use HTTPS for remote access.
