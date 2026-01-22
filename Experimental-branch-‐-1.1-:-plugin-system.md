<img width="520" height="112" alt="experimental branch banner" src="https://github.com/user-attachments/assets/3c2e79a0-6dc6-445d-ad69-22d6797635d6" />

# Why a plugin system?

Quick answer: to make contributing easier.

This allows for severing the core app logic from experimental additions. The main features, like the behaviour of the document editor or the management of plugins, will be located directly inside the `src/` folder, and the extra features that need testing or that don't need to interact directly with the core code will be in the `src/plugins/` folder.

# Structure of a plugin

The plugins structure will be almost the same as the app structure:

```
plugin/
├─components/
│ ├─component1/
│ │ ├─ol-component1.js
│ │ └─style.css
│ ├─component2/
│ │ ├─ol-component2.js
│ │ └─style.css
└─entries.json
```

⚠️Please note that this specification will most likely evolve later.

First, each folder within `components/` represents a component. A component can be anything displayed on-screen, from a simple button to a whole sidebar.  
Every component must be registered in the `registries.json` file, whose syntax will be described later. 

## `registries.json`

```json
{
    "items": [
        {
            "object": "folder.subfolder.file:object",
            "registry": "components.toolbar_section"
        }
    ]
}
```

_NB: I have to redo the registries system_

To understand what's going on here, you have to know about the registries system.

First, a registry entry is composed of a path. This path is composed of a namespace and a key: `"namespace.key"`. 