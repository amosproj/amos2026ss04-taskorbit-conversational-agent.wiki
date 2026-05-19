#  Agent Configuration Management
    
     This system allows users to persist, retrieve, and manage modular agent definitions. It follows a JSON-based
     storage pattern to ensure the frontend can save complex pipeline settings without backend schema changes.
    
    ## Overview

    ** **Storage:**** PostgreSQL with JSONB blobs for configuration data.
     **Versioning:** Supports "Save as new" to branch existing configurations.
     **Smart Update:** Uses PUT logic to overwrite active configurations without ID collision.

    The Team Relay
   
   Database Foundation:** @djv03 (Vineesh) - Implemented the `AgentConfiguration` model and sync CRUD logic.
   **Save/Load Bridge:** @Asadraza17 (Asad) - Built the POST endpoint and the initial "Load Agent" UI components.
   
   **Management Lifecycle:** @shikharthakur2404 (Shikhar) - Implemented PUT/DELETE logic, UI management (Update/Delete buttons), and full backend test coverage.
   
    ## UI Features
    1. **Save:** Creates a fresh entry in the database.
    2. **Load:** Re-populates the entire configuration form from a saved JSON blob.
    3. **Update:** (Smart Overwrite) Modifies the currently loaded agent ID.
    4. **Delete:** Removes the agent from the database via the "Load agent" dropdown.