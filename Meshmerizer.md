# Overview

Meshmerizer is the standard 3D mesh generation engine for Akisim/OpenSim. It converts primitive shapes, sculpted objects, and mesh assets into triangular meshes used by physics engines and rendering systems. This module implements the `IMesher` interface and provides comprehensive mesh generation capabilities for all types of 3D objects in virtual worlds.

## Location

- **File**: `src/OpenSim.Region.PhysicsModule.Meshing/Meshmerizer/Meshmerizer.cs`
- **Namespace**: `OpenSim.Region.PhysicsModule.Meshing`
- **Interfaces**: `IMesher`, `INonSharedRegionModule`

## Core Functionality

### Mesh Generation Capabilities

Meshmerizer can generate collision and visual meshes for:
- **Basic Primitives**: Box, cylinder, sphere, torus, tube, ring
- **Complex Shapes**: Parametric primitives with path and profile modifications
- **Sculpted Objects**: Custom shapes using sculpt textures and heightmaps
- **Mesh Objects**: Imported 3D models in Collada format
- **Linked Objects**: Multi-part objects with proper mesh combining

### Supported Shape Types

#### Primitive Shapes
- **Box**: Simple rectangular prisms
- **Cylinder**: Round columns and tubes
- **Prism**: Triangular and polygonal extrusions
- **Sphere**: Perfect and modified spherical shapes
- **Torus**: Donut-shaped objects
- **Tube**: Hollow cylindrical shapes
- **Ring**: Flat ring shapes

#### Advanced Features
- **Path Modifications**: Twist, taper, shear, scale along extrusion path
- **Profile Modifications**: Hollowing, begin/end cuts, curve modifications
- **Level of Detail (LOD)**: Adaptive mesh resolution based on distance/importance
- **Physics vs Visual**: Different mesh resolutions for physics and rendering

## Configuration

### Basic Configuration
```ini
[Startup]
meshing = Meshmerizer

[Mesh]
; Enable detailed mesh logging
LogMeshDetails = false

; Use mesh physics from mesh objects (recommended)
UseMeshiesPhysicsMesh = true

; Cache sculpt map decoding results
CacheSculptMaps = true

; Directory for sculpt map cache
DecodedSculptMapPath = j2kDecodeCache
```

### Performance Settings
```ini
[Mesh]
; Minimum size for complex meshing (smaller objects use bounding boxes)
MinSizeForComplexMesh = 0.2

; Enable mesh caching to improve performance
UseMeshCache = true

; Maximum vertices in generated meshes
MaxMeshVertices = 8192
```

## Technical Implementation

### Mesh Generation Pipeline

1. **Shape Analysis**: Determines primitive type and parameters
2. **LOD Calculation**: Computes appropriate mesh resolution
3. **Cache Check**: Looks for existing cached mesh
4. **Geometry Generation**: Creates vertex and triangle data
5. **Optimization**: Removes duplicate vertices, optimizes topology
6. **Caching**: Stores result for future use
7. **Return**: Provides `IMesh` interface to caller

### PrimMesher Integration

Meshmerizer uses the PrimMesher library for core geometry generation:
- **Parametric Generation**: Mathematically precise primitive shapes
- **Path Extrusion**: Complex 3D extrusion along parametric paths
- **Profile Shaping**: Cross-sectional shape modification
- **UV Mapping**: Automatic texture coordinate generation

### Sculpt Map Processing

For sculpted objects, Meshmerizer:
- **Decodes Textures**: Processes JPEG2000 sculpt maps
- **Height Mapping**: Converts grayscale to 3D displacement
- **Mesh Subdivision**: Creates appropriate vertex density
- **Surface Smoothing**: Applies smoothing algorithms
- **Cache Management**: Stores decoded results for reuse

### Mesh Asset Handling

For uploaded mesh objects:
- **Collada Parsing**: Reads DAE mesh files
- **LOD Selection**: Chooses appropriate detail level
- **Physics Mesh**: Uses dedicated physics mesh if available
- **Validation**: Ensures mesh data integrity
- **Optimization**: Reduces polygon count when necessary

## Performance Features

### Mesh Caching System

- **Hash-based Lookup**: Uses shape parameters to generate unique keys
- **Memory Management**: LRU cache with configurable size limits
- **Persistent Cache**: Optional disk-based caching for sculpt maps
- **Cache Statistics**: Tracking hit/miss ratios for optimization

### Level of Detail (LOD)

Automatic mesh resolution adjustment based on:
- **Distance**: Closer objects get higher detail
- **Size**: Larger objects get more vertices
- **Importance**: Physics meshes vs visual meshes
- **Performance**: Dynamic adjustment based on system load

### Optimization Techniques

- **Vertex Deduplication**: Removes duplicate vertices
- **Triangle Optimization**: Improves mesh topology
- **Bounding Box Fallback**: Simple boxes for very small objects
- **Early Termination**: Skips expensive operations when unnecessary

## Memory Management

### Resource Usage
- **Vertex Pools**: Reused vertex objects to reduce garbage collection
- **Triangle Pools**: Reused triangle objects for efficiency
- **Texture Cache**: Cached decoded sculpt textures
- **Mesh Cache**: Cached final mesh results

### Memory Limits
- Configurable maximum vertices per mesh
- Automatic mesh simplification when limits exceeded  
- Garbage collection optimization through object reuse
- Memory pressure detection and response

## Error Handling

### Fallback Mechanisms
- **Simple Box**: When complex meshing fails
- **Reduced Detail**: Automatic LOD reduction on errors
- **Cache Recovery**: Rebuilding corrupted cache entries
- **Graceful Degradation**: Partial meshes rather than complete failure

### Logging and Debugging
- **Detailed Logging**: Optional verbose mesh generation logging
- **Performance Metrics**: Timing information for optimization
- **Error Reporting**: Clear error messages for troubleshooting
- **Debug Visualization**: Optional mesh dumping for inspection

## Integration Points

### Physics Engine Integration
- Provides collision meshes to physics engines (BulletSim, ubODE, etc.)
- Supports convex hull generation for physics optimization
- Handles physics-specific mesh requirements
- Manages physics/visual mesh differences

### Rendering System
- Generates visual meshes for OpenGL rendering
- Provides texture coordinate information
- Supports multiple LOD levels
- Handles transparency and alpha textures

### Asset System
- Integrates with asset caching and retrieval
- Processes sculpt textures and mesh assets
- Handles asset validation and error recovery
- Supports streaming asset loading

## Module Lifecycle

### Initialization
- **Configuration Loading**: Reads meshing settings from config
- **Cache Setup**: Initializes mesh and sculpt caches
- **Directory Creation**: Sets up sculpt cache directory
- **Performance Tuning**: Applies optimization settings

### Runtime Operations
- **Mesh Generation**: On-demand mesh creation
- **Cache Management**: Automatic cache cleanup and optimization
- **Performance Monitoring**: Tracks generation times and success rates
- **Resource Management**: Memory and CPU usage optimization

### Cleanup
- **Cache Flushing**: Saves important cached data
- **Resource Disposal**: Proper cleanup of native resources
- **Statistics Reporting**: Final performance metrics

## Common Use Cases

### Content Creation
- Building tools that need mesh previews
- Physics simulation setup
- Collision detection configuration
- Custom content import workflows

### Performance Optimization
- LOD system configuration
- Physics mesh optimization
- Memory usage reduction
- Cache tuning and optimization

### Debugging and Development
- Mesh quality verification
- Performance bottleneck identification
- Asset validation and testing
- Physics debugging support

## Troubleshooting

### Common Issues
- **High Memory Usage**: Check cache sizes and mesh complexity
- **Slow Performance**: Review LOD settings and cache hit rates
- **Mesh Corruption**: Validate input assets and check for cache corruption
- **Physics Problems**: Verify physics mesh generation settings

### Debug Tools
- Enable `LogMeshDetails` for verbose logging
- Use mesh dumping features for visual inspection
- Monitor cache statistics for performance tuning
- Check sculpt cache directory for storage issues

## Dependencies

### Core Libraries
- **PrimMesher**: Parametric mesh generation library
- **OpenMetaverse**: 3D math and data structures
- **System.Drawing**: Image processing for sculpt maps
- **CSJ2K**: JPEG2000 decoder for sculpt textures

### OpenSim Integration
- **OpenSim.Framework**: Core framework components
- **OpenSim.Region.Framework**: Scene and region interfaces
- **OpenSim.Region.PhysicsModules.SharedBase**: Physics integration

## Performance Characteristics

- **Mesh Generation**: Typically 1-50ms per object depending on complexity
- **Cache Hit Rate**: Usually >90% in normal operation
- **Memory Usage**: 10-100MB typical, up to 500MB for complex scenes
- **Scalability**: Handles thousands of objects efficiently with proper caching



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: