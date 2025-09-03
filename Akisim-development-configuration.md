# Makefile configuration

``` mermaid
graph TD
    subgraph Linux["🐧 Linux Configuration"]
        direction TB
        HOME["$HOME"]
        
        subgraph OpenSim_L["opensim/"]
            PACK_L["packaging/<br/>(PACKAGING_DIR)"]
            GRID_L["grid/"]
            AKISIM_L["akisim/<br/>(DEST_DIR)"]
            BIN_DEST_L["bin/"]
        end
        
        subgraph SRC_L["src/"]
            AKISIM_SRC_L["akisim/<br/>(SOURCE_DIR)"]
            SLN_L["Akisim.sln<br/>(SOLUTION)"]
            BIN_SRC_L["bin/<br/>(SRC_BIN)"]
            DOC_L["doc/"]
            BIN_DELTA_L["bin_delta/"]
            DEREOS_L["dereos_kosuai/<br/>(DELTA_BIN)"]
        end
        
        HOME --> OpenSim_L
        HOME --> SRC_L
        GRID_L --> AKISIM_L
        AKISIM_L --> BIN_DEST_L
        AKISIM_SRC_L --> SLN_L
        AKISIM_SRC_L --> BIN_SRC_L
        AKISIM_SRC_L --> DOC_L
        DOC_L --> BIN_DELTA_L
        BIN_DELTA_L --> DEREOS_L
    end
    
    Linux ~~~ Windows
    
    subgraph Windows["🪟 Windows Configuration"]
        direction TB
        DRIVE["/d/ieu/"]
        
        subgraph OpenSim_W["opensim/"]
            PACK_W["packaging/<br/>(PACKAGING_DIR)"]
            GRID_W["grid/"]
            AKISIM_AKIWIN["akisim_akiwin/"]
            DELTA_W["delta/<br/>(DELTA_BIN)"]
            AKISIM_DEREOS["akisim_dereos/"]
            KOSUAI["KoSuai/<br/>(DEST_DIR)"]
            BIN_DEST_W["bin/"]
        end
        
        subgraph DEV_W["develop/"]
            AKISIM_SRC_W["akisim/<br/>(SOURCE_DIR)"]
            SLN_W["Akisim.sln<br/>(SOLUTION)"]
            BIN_SRC_W["bin/<br/>(SRC_BIN)"]
        end
        
        DRIVE --> OpenSim_W
        DRIVE --> DEV_W
        GRID_W --> AKISIM_AKIWIN
        GRID_W --> AKISIM_DEREOS
        AKISIM_AKIWIN --> DELTA_W
        AKISIM_DEREOS --> KOSUAI
        KOSUAI --> BIN_DEST_W
        AKISIM_SRC_W --> SLN_W
        AKISIM_SRC_W --> BIN_SRC_W
    end
    
    %% Deployment flows
    BIN_SRC_L -.->|" deploy"| BIN_DEST_L
    DEREOS_L -.->|" overlay"| BIN_DEST_L
    
    BIN_SRC_W -.->|" deploy"| BIN_DEST_W
    DELTA_W -.->|" overlay"| BIN_DEST_W
    
    %% Packaging flows
    AKISIM_SRC_L -.->|"📋 package"| PACK_L
    AKISIM_SRC_W -.->|"📋 package"| PACK_W
    
    %% Styling
    classDef sourceDir fill:#fbbf24,stroke:#d97706,stroke-width:2px
    classDef destDir fill:#dbeafe,stroke:#60a5fa,stroke-width:2px
    classDef binDir fill:#fed7aa,stroke:#ea580c,stroke-width:2px
    classDef solutionFile fill:#fde68a,stroke:#f59e0b,stroke-width:2px
    classDef osDir fill:#e5e7eb,stroke:#9ca3af,stroke-width:1px
    
    class AKISIM_SRC_L,AKISIM_SRC_W sourceDir
    class AKISIM_L,KOSUAI,PACK_L,PACK_W destDir
    class BIN_SRC_L,BIN_SRC_W,BIN_DEST_L,BIN_DEST_W,DEREOS_L,DELTA_W binDir
    class SLN_L,SLN_W solutionFile
    class HOME,DRIVE,OpenSim_L,OpenSim_W,SRC_L,DEV_W,GRID_L,GRID_W osDir
```


**Color-coded elements:**

  **Yellow**: Source directories (akisim project folders)
  **Blue**: Destination directories (OpenSim grid/packaging)
  **Orange**: Binary directories (bin folders)
  **Light Yellow**: Solution files (.sln)
  **Gray**: OS/container directories

**Flow indicators:**

  **Deploy arrows**: Show how binaries flow from source to destination
  **Overlay arrows**: Show how delta/additional files are added
  **Package arrows**: Show packaging process

**Key relationships shown:**

1. **Linux**: Source in `$HOME/src/akisim/` → Deploy to `$HOME/opensim/grid/akisim/bin/`
2. **Windows**: Source in `/d/ieu/develop/akisim/` → Deploy to `/d/ieu/opensim/grid/akisim_dereos/KoSuai/bin/`
3. **Delta files**: Additional overlay from `DELTA_BIN` locations
4. **Packaging**: Both configurations can package to their respective packaging directories

The diagram clearly shows how your Makefile coordinates the build, deploy, and package operations across both operating systems with their different path structures.

# Web Links:

# Tags ( links ):
[[AkiSim]]
[[Project: ReStructure]]

# Status: