## Overview

The `UploadObjectAssetModule` is a non-shared region module that provides the capability for viewers to upload complex object assets to the simulator. This module handles the `UploadObjectAsset` capability, which allows clients to upload multi-part objects with detailed geometry, textures, and material properties.

## Location

- **File**: `src/OpenSim.Region.ClientStack.LindenCaps/ObjectCaps/UploadObjectAssetModule.cs`
- **Namespace**: `OpenSim.Region.ClientStack.Linden`
- **Interface**: `INonSharedRegionModule`

## Functionality

### Core Purpose

The module processes upload requests for complex 3D objects that can contain:
- Multiple linked prims
- Sculpted/mesh geometry
- Flexible properties
- Light properties
- Projection properties
- Complex texture mapping
- Material properties

### Capability Registration

- **Capability Name**: `UploadObjectAsset`
- **HTTP Method**: POST
- **Endpoint**: Random UUID-based path
- **Registration**: During `OnRegisterCaps` event

## Supported Object Features

### Geometry Types
- **Sculpted Prims**: Objects with custom sculpt maps
- **Flexible Objects**: Physics-enabled flexible prims
- **Light Sources**: Objects with light emission properties
- **Projection**: Objects with texture projection capabilities

### Object Properties
- Path parameters (begin, end, curve, scale, shear, etc.)
- Profile parameters (begin, end, curve, hollow)
- Material properties
- Texture mapping and UV coordinates
- Color and transparency
- Bump mapping and glow effects

### Multi-Part Objects
- Supports uploading multiple linked objects
- Automatic linking of related parts
- Maintains relative positioning and rotation
- Preserves parent-child relationships

## Technical Implementation

### Message Processing

The module deserializes `UploadObjectAssetMessage` objects containing:

```
Objects[] - Array of object definitions
├── Position - 3D position vector
├── Rotation - Quaternion rotation
├── Scale - 3D scale vector
├── Name - Object name
├── GroupID - Group ownership
├── Faces[] - Texture face definitions
│   ├── ImageID - Texture UUID
│   ├── Color - RGBA color values
│   ├── Scaling/Offset - UV mapping
│   └── Material flags
└── ExtraParams[] - Special properties
    ├── Sculpt data
    ├── Flexible properties
    ├── Light properties
    └── Projection data
```

### Object Creation Process

1. **Validation**: Checks user presence and permissions
2. **Deserialization**: Parses the upload message
3. **Geometry Creation**: Creates `PrimitiveBaseShape` for each object
4. **Property Application**: Applies materials, textures, and special effects
5. **Scene Integration**: Adds objects to the scene
6. **Linking**: Links multi-part objects together
7. **Response**: Returns object local ID to client

### Permission Checks

- Validates user can rez objects in the target location
- Uses `m_scene.Permissions.CanRezObject()` for authorization
- Positions objects relative to avatar location

## Module Lifecycle

### Initialization
- `Initialise(IConfigSource)`: Basic initialization (currently empty)
- `AddRegion(Scene)`: Stores scene reference
- `RegionLoaded(Scene)`: Registers capability handler

### Registration
- Registers `UploadObjectAsset` capability on agent login
- Uses random UUID-based endpoint for security

### Cleanup
- `RemoveRegion(Scene)`: Unregisters capability handler
- `Close()`: Cleanup operations

## Configuration

This module requires no specific configuration options and is loaded automatically by the module factory.

## Error Handling

- **Invalid Message**: Returns HTTP 400 Bad Request
- **Missing User**: Returns HTTP 410 Gone  
- **Permission Denied**: Silently fails object creation
- **Processing Errors**: Returns HTTP 400 Bad Request

## Security Considerations

- Uses random UUID endpoints to prevent capability URL guessing
- Validates user presence before processing
- Enforces standard object rezzing permissions
- Maintains proper ownership and creator information

## Dependencies

- **OpenMetaverse**: For 3D math and messaging
- **OpenSim.Framework**: Core framework components
- **Scene Management**: For object creation and placement
- **Permissions System**: For authorization checks

## Usage Context

This module is essential for:
- Third-party content creation tools
- Advanced building applications
- Mesh and sculpt uploading
- Complex multi-prim object creation
- Professional content development workflows

The module works in conjunction with other upload capabilities and the broader asset management system to provide comprehensive content creation support.


# Web Links:

# Tags ( links ):
[[AkiSim]]

# Status: