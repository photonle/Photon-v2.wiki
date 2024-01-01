Photon 2 uses a custom content and library system to load and manage user-created data. This includes vehicle profiles, components, input configurations, user commands, and more. It allows for content to be easily exported and drastically reduces "data duplication" between multiple objects.

For example, a "fleet" of alike vehicles can use a custom siren configuration that only needs to be defined once. This configuration can be edited or updated without any need to subsequently update each vehicle file.

# Data Sources
Most Library entries can be loaded through both Lua and user-writable JSON files. (Note: as of writing (December 13th, 2023), components and vehicle profiles do not yet support loading from JSON due to their complexity, but the feature is planned.)

# Advanced
The Library system is actually paired with a discreet system called the `Index`, which manages "compiled" entries from the Library. Raw data is kept within the Library, while compiled versions are kept within the Index. The "compilation" process performs optimizations and mapping, and adds underlying functionality to the objects. 

Data from the Library entry is also frequently mutated to more appropriate data types for internal operations (although the original Library entry is kept intact).

The Index system also supports a "lazy-loading" pattern, which prevents unused Library entries from unnecessarily compiling and using more memory than necessary.