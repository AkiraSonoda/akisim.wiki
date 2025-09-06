# ubODEMeshmerizer Documentation

## Overview

The `ubODEMeshmerizer` is a specialized mesh generation module for OpenSim's ubODE physics engine. It implements the `IMesher` interface to create physics-compatible 3D meshes from primitive shapes, sculpted prims, and uploaded mesh assets. This meshmerizer is specifically optimized for the ubODE physics engine and provides advanced mesh caching and convex hull generation capabilities.

## Architecture

### Module Structure

The `ubMeshmerizer` class implements both `IMesher` and `INonSharedRegionModule` interfaces, making it a region-specific physics module that can be dynamically loaded and configured.

**Key Components:**
- **Mesh Generation Engine** - Creates meshes from various prim types
- **File Cache System** - Persistent mesh storage for performance optimization
- **Convex Hull Generator** - Creates convex collision meshes for physics
- **Memory Management** - Reference counting and mesh lifecycle management

### Class Hierarchy

```
ubMeshmerizer : IMesher, INonSharedRegionModule
├── Mesh Generation Methods
│   ├── CreateMeshFromPrimMesher()
│   ├── GenerateCoordsAndFacesFromPrimMeshData()
│   ├── GenerateCoordsAndFacesFromPrimSculptData()
│   └── GenerateCoordsAndFacesFromPrimShapeData()
├── Cache Management
│   ├── GetFromFileCache()
│   ├── StoreToFileCache()
│   └── ExpireFileCache()
└── Memory Management
    ├── GetMesh()
    ├── ReleaseMesh()
    └── ExpireReleaseMeshs()
```

## Configuration

### Startup Configuration

The module is enabled via the `[Startup]` section in OpenSim.ini:

```ini
[Startup]
meshing = ubODEMeshmerizer
```

### Mesh Configuration Options

Configure mesh behavior in the `[Mesh]` section:

```ini
[Mesh]
; Use mesh physics data from uploaded mesh assets
UseMeshiesPhysicsMesh = true

; Generate convex hulls for primitive shapes
ConvexPrims = true

; Generate convex hulls for sculpted prims
ConvexSculpts = true

; Enable persistent mesh file caching
MeshFileCache = true

; Directory path for mesh cache (relative to bin/)
MeshFileCachePath = MeshCache

; Cache expiration time in hours
MeshFileCacheExpireHours = 48.0

; Enable automatic cache cleanup
MeshFileCacheDoExpire = true
```

## Mesh Generation Process

### 1. Mesh Type Detection

The meshmerizer handles three types of geometry:

- **Primitive Shapes** - Basic geometric forms (box, cylinder, sphere, etc.)
- **Sculpted Prims** - Meshes generated from JPEG height/displacement maps
- **Uploaded Meshes** - 3D models uploaded as mesh assets

### 2. Mesh Processing Pipeline

```
Input Prim → Shape Analysis → Mesh Generation → Convex Processing → Caching → Output Mesh
```

#### Processing Steps:
1. **Shape Analysis** - Determines prim type and extracts parameters
2. **Coordinate Generation** - Creates vertex positions and face indices
3. **Convex Hull Creation** - Generates simplified collision meshes (optional)
4. **Mesh Optimization** - Removes degenerate triangles and optimizes structure
5. **Caching** - Stores processed meshes for reuse

### 3. Mesh Asset Processing

For uploaded mesh assets, the system:
- Deserializes LLSD binary mesh data
- Extracts physics mesh or convex hull data
- Decompresses mesh geometry using Deflate
- Processes multiple LOD levels and submeshes
- Handles both full mesh and convex decomposition data

## Caching System

### File Cache Architecture

The mesh cache uses a hierarchical directory structure:
```
MeshCache/
├── 0/
│   ├── 0123456789abcdef...
│   └── 0987654321fedcba...
├── 1/
├── ...
└── cntr (control file)
```

### Cache Benefits
- **Performance** - Eliminates redundant mesh generation
- **Consistency** - Identical meshes always produce identical results
- **Scalability** - Reduces CPU load during region startup

### Cache Management
- **Automatic Expiration** - Removes old cached meshes based on access time
- **Validation** - Ensures cache integrity on startup
- **Thread Safety** - Uses file locking for concurrent access

## Memory Management

### Reference Counting System

The meshmerizer uses a sophisticated reference counting system:

- **Active Meshes** (`m_uniqueMeshes`) - Currently in use by physics objects
- **Released Meshes** (`m_uniqueReleasedMeshes`) - Available for reuse
- **Automatic Cleanup** - Expired meshes are garbage collected

### Mesh Lifecycle

```
Create → Use → Release → Expire → Destroy
   ↑                ↓
   └── Reuse ←──────┘
```

## Convex Hull Generation

### Purpose
Convex hulls provide simplified collision meshes for physics simulation, offering:
- **Performance** - Faster collision detection
- **Stability** - More predictable physics behavior
- **Memory Efficiency** - Reduced memory usage

### Implementation
- Uses the ConvexDecompositionDotNet library
- Configurable maximum vertices (default: 256)
- Fallback to original mesh if hull generation fails
- Support for multiple convex hulls per complex mesh

## Performance Optimizations

### Unsafe Code Usage
The module uses unsafe pointer operations for:
- Fast binary data processing
- Efficient mesh data parsing
- Reduced garbage collection pressure

### Memory Optimizations
- **Mesh Scaling** - Unit meshes scaled to required size
- **Data Reuse** - Identical meshes share data structures
- **Pinned Memory** - ODE-specific memory allocation patterns

## API Reference

### Primary Methods

#### `CreateMesh(string primName, PrimitiveBaseShape primShape, Vector3 size, float lod, bool isPhysical, bool convex, bool forOde)`
Creates a new physics mesh for the specified primitive.

**Parameters:**
- `primName` - Descriptive name for debugging
- `primShape` - OpenSim primitive shape data
- `size` - World-space dimensions
- `lod` - Level of detail (0.0-1.0)
- `isPhysical` - Whether mesh is for physics simulation
- `convex` - Generate convex hull instead of detailed mesh
- `forOde` - Use ODE-specific optimizations

#### `GetMesh()` and `ReleaseMesh()`
Memory management methods for mesh lifecycle control.

### Configuration Methods

#### `GetMeshUniqueKey()`
Generates unique identifiers for mesh caching based on shape parameters.

#### `checkCache()`
Validates and initializes the file cache system.

## Integration Points

### Physics Engine Integration
- Designed specifically for ubODE physics engine
- Supports ODE-specific mesh formats and optimizations
- Handles physics-specific requirements (convex meshes, memory pinning)

### Region Module System
- Implements `INonSharedRegionModule` for per-region instances
- Registers as `IMesher` service provider
- Lifecycle management through region events

## Troubleshooting

### Common Issues

1. **Cache Validation Failures**
   - Check file system permissions
   - Ensure adequate disk space
   - Verify cache directory accessibility

2. **Mesh Generation Errors**
   - Examine sculpt texture validity
   - Check mesh asset format compatibility
   - Verify primitive parameter ranges

3. **Performance Issues**
   - Monitor cache hit rates
   - Adjust cache expiration settings
   - Consider convex mesh usage

### Debugging Features

- Extensive logging via log4net
- Mesh dump functionality for visual inspection
- Cache statistics and monitoring
- Error reporting with context information

## Technical Specifications

### Supported Formats
- **Primitive Shapes** - All OpenSim geometric primitives
- **Sculpt Maps** - JPEG-encoded displacement maps
- **Mesh Assets** - LLSD binary format with Deflate compression
- **Physics Data** - Both full mesh and convex decomposition

### Performance Characteristics
- **Thread Safety** - Full concurrent access support
- **Memory Efficiency** - Reference counting and object reuse
- **I/O Optimization** - Asynchronous file operations where possible
- **Scalability** - Linear performance scaling with mesh complexity

### Dependencies
- **.NET 8.0** - Target framework
- **log4net** - Logging infrastructure
- **OpenMetaverse** - Second Life protocol support
- **PrimMesher** - Geometric primitive generation
- **ConvexDecompositionDotNet** - Convex hull algorithms
- **System.Drawing.Common** - Image processing for sculpts

## Future Considerations

### Potential Enhancements
- **GPU Acceleration** - Compute shader mesh generation
- **Advanced LOD** - Automatic level-of-detail generation
- **Mesh Compression** - Improved cache storage efficiency
- **Streaming** - Dynamic mesh loading for large regions

### Compatibility Notes
- Designed for ubODE physics engine specifically
- May require modification for other physics engines
- Cache format may change between versions
- Configuration options subject to evolution


# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: