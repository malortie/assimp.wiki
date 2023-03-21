Assimp Half-Life 1 MDL importer

* [Credits](#Credits)
* [Drawbacks](#Drawbacks)
  * [Increased data size](#Increased-data-size)
* [Problems & solutions found](#Problems-&-solutions-found)
  * [Vertices positions & normals in local bone space](#Vertices-positions-&-normals-in-local-bone-space)
  * [Unique node names](#Unique-node-names)
    * [Unique name generator](#Unique-name-generator)
* [Configuration properties](#Configuration-properties)
* [Imported data](#Imported-data)
  * [Materials](#Materials)
  * [Skins](#Skins)
  * [Custom nodes](#Custom-nodes)
    * [Global info node](#Global-info-node)
    * [Bodyparts node](#Bodyparts-node)
    * [Bones node](#Bones-node)
    * [Bone controllers node](#Bone-controllers-node)
    * [Sequence infos node](#Sequence-infos-node)
      * [Blend controllers node](#Blend-controllers-node)
      * [Animation events node](#Animation-events-node)
    * [Sequence groups node](#Sequence-groups-node)
    * [Sequence transition graph node](#Sequence-transition-graph-node)
    * [Attachments node](#Attachments-node)
    * [Hitboxes node](#Hitboxes-node)

# Credits

* [Assimp](http://assimp.org/) - Help & support.
* [Valve Developer Community](https://developer.valvesoftware.com/wiki/Main_Page) - Miscellaneous.
* [Half-Life 1 SDK](https://github.com/ValveSoftware/halflife) - Source code reference & snippets.
* [Source SDK](https://github.com/ValveSoftware/source-sdk-2013) - Source code reference & snippets.
* [the303.org](http://www.the303.org/) - Texture properties & shading techniques used in the game.

# Drawbacks

## Increased data size

As explained in the MDL structure, vertices are stored per model rather than by mesh. In the game, this has the benefit of reusing the same vertices for multiple meshes. Assimp stores vertices per mesh. In order to convert MDL vertices data to Assimp vertices data, vertices have to be duplicated, which increases data size.

Additionally, Half-Life 1 models store the triangles info either as [strips](https://en.wikipedia.org/wiki/Triangle_strip) or [fans](https://en.wikipedia.org/wiki/Triangle_fan). This has the benefit of requiring less memory than using 3 consecutive indices for a single triangle. In order to convert MDL triangles to Assimp triangles data, triangle [strips](https://en.wikipedia.org/wiki/Triangle_strip) and [fans](https://en.wikipedia.org/wiki/Triangle_fan) need to be converted to regular triangles with 3 consecutive indices.

# Problems & solutions found.

## Vertices positions & normals in local bone space

As explained in the [MDL file format](https://github.com/malortie/assimp/wiki/MDL:-Half-Life-1-file-format), bones are stored in local space. The same is done for the vertices and normals. To be consistent with the way information is stored in Assimp, the importer will transform the vertices and normals into bind pose.

## Unique node names

According to Assimp's documentation, any referenced node must have a unique name. Due to the way StudioMDL works (The tool used to compile HL1 models), and how the model was created, it is possible to have bodyparts; models; sequences; sequence groups with duplicate and or empty names. The following cases have been reproduced in StudioMDL:

* It is possible to compile an SMD that contains bodyparts with duplicate or empty names.
* It is possible to compile an SMD that contains models with duplicate names. However, models cannot have empty names since they refer to the SMD file name used for 
each model.
* It is **not** possible to compile an SMD that has bones with duplicate and or empty names.
* It is possible to compile an SMD that has sequences with duplicate and or empty names.
* It is possible to compile an SMD that has sequence groups with duplicate and or empty names.

*Note:*

* *There exist models from the game, such as chumtoad.mdl, that have unnamed bones. The cause might be because these would have been compiled in an earlier version of StudioMDL.*

### Unique name generator

To solve the problem of duplicate and empty names, the Half-Life 1 MDL importer implementation uses a component to generate unique names, using the names of the duplicates as a base.

Example

```
// Before

1. item 1
2. item 2
3. item 3
4. item 1  <---- duplicate

...

// After

1. item 1
2. item 2
3. item 3
4. item 1_0  <---- unique

...
```

For empty names, the unique name generator uses a template name as a base to generate unique names. For instance, when reading bodyparts and checking for empty bodypart names, the MDL implementation tells the generator to use the template name "Bodypart".

Example. Given a template name "item".

```
// Before

1.         <---- empty
2. item 2
3.         <---- empty
4. item 1

...

// After

1. item    <---- unique
2. item 2
3. item_0  <---- unique
4. item 1

...
```

# Configuration properties

The Half-Life 1 MDL implementation has many configuration properties that can be set that can be set before loading a model.

|Property name|Description|Type|Default value|
|:-|:-|:-|:-|
|AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS| Whether the importer will read animations.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATION_EVENTS|Whether the importer will read animation events. This requires AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS needs to be enabled.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_BLEND_CONTROLLERS| Whether the importer will read sequence blend controllers. This requires AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS needs to be enabled.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_SEQUENCE_TRANSITIONS|Whether the importer will read the sequence transition graph. This requires AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS needs to be enabled.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_ATTACHMENTS|Whether the importer will read attachments info.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_BONE_CONTROLLERS|Whether the importer will read bone controllers info.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_HITBOXES|Whether the importer will read hitboxes info.|bool|true|
|AI_CONFIG_IMPORT_MDL_HL1_READ_MISC_GLOBAL_INFO|Whether the importer will read miscellaneous global model info.|bool|true|

# Imported data

Half-Life 1 model data is stored either by using the default Assimp structures or in custom nodes. See below.

## Materials

The Half-Life 1 engine does not have a [material system](https://en.wikipedia.org/wiki/Materials_system). Each texture consists of a 8-bit bitmap, which can store up to 256 colors.

 Textures that must use different rendering techniques are given special [flags](https://github.com/ValveSoftware/halflife/blob/c7240b965743a53a29491dd49320c88eecf6257b/engine/studio.h#L329-L335). These special textures are split in different categories.

* [Flat shaded](#Flat-shaded)
* [Additive](#Additive)
* [Masked](#Masked)
* [Chrome](#Chrome)

### Flat shaded

[Flat shading](https://en.wikipedia.org/wiki/Shading#Flat_shading).

The key `AI_MATKEY_SHADING_MODEL` can be used to check if a texture uses flat shading.

Example

```cpp
aiShadingMode shading_mode;
scene->mMaterials[0]->Get(AI_MATKEY_SHADING_MODEL, shading_mode);

if (shading_mode == aiShadingMode_Flat)
{
    // Texture uses flat shading.
}
```

### Additive

[Blend modes - Addition](https://en.wikipedia.org/wiki/Blend_modes#Addition).

The key `AI_MATKEY_BLEND_FUNC` can be used to check if a texture uses additive blending.

Example

```cpp
aiBlendMode blend_mode;
scene->mMaterials[0]->Get(AI_MATKEY_BLEND_FUNC, blend_mode);

if (blend_mode == aiBlendMode_Additive)
{
    // This is an additive texture.
}
```

### Masked

The last color from the texture's bitmap palette is used to discard pixels that match this color. The flag `aiTextureFlags_useAlpha` can be used to check if a texture supports alpha testing. If the texture supports alpha test, then the transparency color (last palette color) can be obtained by using `AI_MATKEY_COLOR_TRANSPARENT`.

Example

```cpp
int texture_flags;
scene->mMaterials[0]->Get(AI_MATKEY_TEXFLAGS_DIFFUSE(0), texture_flags);

if (texture_flags & aiTextureFlags_UseAlpha) 
{
    // Texture uses alpha test.

    // Get the transparency color.
    aiColor3D transparency_color;
    scene->mMaterials[0]->Get(AI_MATKEY_COLOR_TRANSPARENT, transparency_color);
}

```

### Chrome

According to [this tutorial](http://www.the303.org/tutorials/gold_mdl_chrome.htm), this texture type uses a shading technique called [LitSphere/MatCap](https://www.clicktorelease.com/blog/creating-spherical-environment-mapping-shader/). An example in the game would be the security guard's helmet, or alien grunt armor. The key **"$mat.HL1.chrome"** is used to check if a texture is a chrome texture.

Example

```cpp
int chrome;
scene->mMaterials[0]->Get("$mat.HL1.chrome", aiTextureType_DIFFUSE, 0, chrome);

if (chrome)
{
    // This is a chrome texture.
}
```

## Skins

Half-Life 1 models may have skin families, which are a set of textures that can replace other textures at run time in the game. 

The number of replacable textures for a given material can be found by checking its texture count.

Example

```cpp

// Get the number of replacable textures for the given material.
// This 'includes' the default texture.
int num_replacable_textures = scene->mMaterials[0]->GetTextureCount(aiTextureType_DIFFUSE);
```

## Custom nodes

### Global info node

The node **<MDL_global_info>** stores global information about the model.

```cpp
// Get the global info node.
auto global_info = scene->mRootNode->FindNode("<MDL_global_info>");

// Read the model file format version.
int version;
global_info->mMetaData->Get("Version", version);

// Read the number of bodyparts in the model.
int num_bodyparts;
global_info->mMetaData->Get("NumBodyparts", num_bodyparts);

// Read the number of models, or 'sub models'.
int num_models;
global_info->mMetaData->Get("NumModels", num_models);

// Read the number of bones.
int num_bones;
global_info->mMetaData->Get("NumBones", num_bones);

// Read the number of attachments.
int num_attachments;
global_info->mMetaData->Get("NumAttachments", num_attachments);

// Read the number of skins.
int num_skins;
global_info->mMetaData->Get("NumSkinFamilies", num_skins);

// Read the number of hitboxes.
int num_hitboxes;
global_info->mMetaData->Get("NumHitboxes", num_hitboxes);

// Read the number of bone controllers.
int num_bone_controllers;
global_info->mMetaData->Get("NumBoneControllers", num_bone_controllers);

// Read the number of sequences.
int num_sequences;
global_info->mMetaData->Get("NumSequences", num_sequences);

// Read the number of available blend controllers.
int num_blend_controllers;
global_info->mMetaData->Get("NumBlendControllers", num_blend_controllers);

// Read the number of nodes in the sequence transition graph.
int num_transition_nodes;
global_info->mMetaData->Get("NumTransitionNodes", num_transition_nodes);
```

The following information is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_MISC_GLOBAL_INFO](#Configuration-properties) is true.

```cpp
// Read the eye position.
aiVector3D eye_position;
global_info->mMetaData->Get("EyePosition", eye_position);

// Read the hull box min and max extents.
aiVector3D hull[2];
global_info->mMetaData->Get("HullMin", hull[0]);
global_info->mMetaData->Get("HullMax", hull[1]);

// Read the collision box min and max extents.
aiVector3D cbox[2];
global_info->mMetaData->Get("CollisionMin", cbox[0]);
global_info->mMetaData->Get("CollisionMax", cbox[1]);
```

### Bodyparts node

The node **<MDL_bodyparts>** stores the hierarchy of every bodypart, model, mesh. This allows to only draw the meshes that are part of a model. For example, if the imported model features different head meshes and you only wish to display the first head, then simply find the model and it will give you the indices of every mesh that is part of the model.

Examples

```cpp
// Get the bodyparts node.
auto bodyparts = scene->mRootNode->FindNode("<MDL_bodyparts>");

// Get the first bodypart.
auto first_bodypart = bodyparts->mChildren[0];

// Get the base of the bodypart. 
// See MDL format for more info.
int base;
first_bodypart->mMetaData->Get("Base", base);

// Get the first model.
auto first_model = first_bodypart->mChildren[0];

// Find a model named "My Model".
auto my_model = first_bodypart->FindNode("My Model");

// Get the first mesh index for a model.
auto first_model_mesh = my_model->mMeshes[0];
```

### Bones node

The node **<MDL_bones>** stores the bone hierarchy of the entire model and contains all bone transformations in local space.

Examples

#### [master](https://github.com/assimp/assimp/tree/master)

```cpp
// Get the bones node that contains all MDL bones.
auto mdl_bones = scene->mRootNode->FindNode("<MDL_bones>");

// Get the first MDL root bone.
auto first_mdl_root_bone = mdl_bones->mChildren[0];

// Get the name of the first MDL root bone.
aiString first_mdl_root_bone_name = first_mdl_root_bone->mName;

// Find a bone named "My Bone".
auto my_bone = mdl_bones->FindNode("My Bone");

// Get the local transformation bone.
auto my_bone_local_transform = my_bone->mTransformation;

// Get the absolute bone transform.
auto my_bone_abs_transform = my_bone->mParent->mTransformation * my_bone_local_transform;
```

#### <=[v5.2.5](https://github.com/assimp/assimp/releases/tag/v5.2.5)

```cpp
// Get the bones node.
auto bones = scene->mRootNode->FindNode("<MDL_bones>");

// Get the first bone.
auto first_bone = bones->mChildren[0];

// Get the name of the first bone.
aiString first_bone_name = bones->mChildren[0]->mName;

// Find a bone named "My Bone".
auto first_bone = bones->FindNode("My Bone");

// Get the local transformation bone.
auto local_transform = first_bone->mTransformation;

// Get the absolute bone transform.
auto abs_transform = first_bone->mParent->mTransformation * first_bone->mTransformation;
```

### Bone controllers node

*Note: This node is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_BONE_CONTROLLERS](#Configuration-properties) is true.*

The node **<MDL_bone_controllers>** stores information of every bone controller.

Examples

```cpp
// Get the bone controllers node.
auto bone_controllers = scene->mRootNode->FindNode("<MDL_bone_controllers>");

// Get the first bone controller.
auto first_bone_controller = bone_controllers->mChildren[0];

// Read the bone index.
aiString bone_name;
first_bone_controller->mMetaData->Get("Bone", bone_name);

// Get the bone controller's bone node.
auto bone_node = scene->mRootNode->FindNode("<MDL_bones>")->FindNode(bone_name);

// Read the motion flags.
// See the HL1 SDK for more info.
int motion_flags;
first_bone_controller->mMetaData->Get("MotionFlags", motion_flags);

// Read the start value.
float start;
first_bone_controller->mMetaData->Get("Start", start);

// Read the end value. Either the translation or the rotation in degree.
float end;
first_bone_controller->mMetaData->Get("End", end);

// Read the channel.
int channel;
first_bone_controller->mMetaData->Get("Channel", channel);
```

### Sequence infos node

*Note: This node is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS](#Configuration-properties) is true.*

The node **<MDL_sequence_infos>** stores information of every sequence. Every info node is in the same order as each corr sequence stored in the MDL file.

Examples

```cpp
// Get the sequence infos node.
auto sequence_infos = scene->mRootNode->FindNode("<MDL_sequence_infos>");

// Get info for the first sequence.
auto first_sequence_info = sequence_infos->mChildren[0];

// Read the name of the first sequence.
const aiString name = first_sequence_info->mName;

// Read the animation index.
int animation_index;
first_sequence_info->mMetaData->Get("AnimationIndex", animation_index);

// Get the first and second blend animations.
auto first_blended_animation = scene->mAnimations[animation_index];
auto second_blended_animation = scene->mAnimations[animation_index + 1];

// Read the sequence group name.
aiString sequence_group_name;
first_sequence_info->mMetaData->Get("SequenceGroup", sequence_group_name);

// Read the FPS.
float fps;
first_sequence_info->mMetaData->Get("FramesPerSecond", fps);

// Read the number of frames.
int num_frames;
first_sequence_info->mMetaData->Get("NumFrames", num_frames);

// Read the number of blend animations.
int num_blends;
first_sequence_info->mMetaData->Get("NumBlends", num_blends);

// Read the activity.
// See the HL1 SDK for more info.
int activity;
first_sequence_info->mMetaData->Get("Activity", activity);

// Read the activity weight.
int activity_weight;
first_sequence_info->mMetaData->Get("ActivityWeight", activity_weight);

// Read the motion flags.
// See the HL1 SDK for more info.
int motion_flags;
first_sequence_info->mMetaData->Get("MotionFlags", motion_flags);

// Read the motion bone index.
aiString motion_bone_name;
first_sequence_info->mMetaData->Get("MotionBone", motion_bone_name);

// Get the sequence's motion bone node.
auto motion_bone_node =  scene->mRootNode->FindNode("<MDL_bones>")->FindNode(motion_bone_name);

// Read the linear movement vector.
aiVector3D linear_movement;
first_sequence_info->mMetaData->Get("LinearMovement", linear_movement);

// Read the min and max extents of the sequence.
aiVector3D bbox[2];
first_sequence_info->mMetaData->Get("BBMin", bbox[0]);
first_sequence_info->mMetaData->Get("BBMax", bbox[1]);

// Read the entry and exit nodes.
int entry_node, exit_node;
first_sequence_info->mMetaData->Get("EntryNode", entry_node);
first_sequence_info->mMetaData->Get("ExitNode", exit_node);

// Read node flags.
// See the HL1 SDK for more info.
int nodeflags;
first_sequence_info->mMetaData->Get("NodeFlags", nodeflags);

// Read sequence flags.
// See the HL1 SDK for more info.
int flags;
first_sequence_info->mMetaData->Get("Flags", flags);
```

#### Blend controllers node

*Note: This node is only available if both [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS](#Configuration-properties) and [AI_CONFIG_IMPORT_MDL_HL1_READ_BLEND_CONTROLLERS](#Configuration-properties) are true.*

Remember, sequences that contain two blend animations have one blend controller, and sequences with four blend animations contain two blend controllers. When this is the case, the blend controllers info is accessible via the child node **BlendControllers**

Examples

```cpp
// Get info for the first sequence.
auto first_sequence = scene->mRootNode->FindNode("<MDL_sequence_infos>")->mChildren[0];

// Get the blend controllers info node.
auto blend_controllers = first_sequence->FindNode("BlendControllers");

// Get the first blend controller info node.
auto first_blend_controller = blend_controllers->mChildren[0];

// Read the start value.
float start;
first_blend_controller->mMetaData->Get("Start", start);

// Read the end value.
float end;
first_blend_controller->mMetaData->Get("End", end);

// Read the motion flags.
// See the HL1 SDK for more info.
int motion_flags;
first_blend_controller->mMetaData->Get("MotionFlags", motion_flags);
```

#### Animation events node

*Note: This node is only available if both [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS](#Configuration-properties) and [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATION_EVENTS](#Configuration-properties) are true.*

Sequences may store animation events, which are pieces of information used in the game to trigger certain events at a specific frame. Information for animation events is accessible via the node **AnimationEvents**.

Examples

```cpp
// Get info for the first sequence.
auto first_sequence = scene->mRootNode->FindNode("<MDL_sequence_infos>")->mChildren[0];

// Get the animation events node.
auto animation_events = first_sequence->FindNode("AnimationEvents");

// Get the first animation event node.
auto first_animation_event = animation_events->mChildren[0];

// Read the frame.
int frame;
first_animation_event->mMetaData->Get("Frame", frame);

// Read the script event.
// See the Half-Life SDK for more info.
int script_event;
first_animation_event->mMetaData->Get("ScriptEvent", script_event);

// Read options.
aiString options;
first_animation_event->mMetaData->Get("Options", options);
```

### Sequence groups node

*Note: This node is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS](#Configuration-properties) is true.*

The node **<MDL_sequence_groups>** stores information of every sequence group.

Examples

```cpp
// Get the sequence groups node.
auto sequence_groups = scene->mRootNode->FindNode("<MDL_sequence_groups>");

// Get the first sequence group.
auto first_sequence_group = sequence_groups->mChildren[0];

// Read the sequence group label.
aiString label = first_sequence_group->mName;

// Read the sequence group file name.
aiString file_name;
first_sequence_group->mMetaData->Get("File", file_name);
```

### Sequence transition graph node

*Note: This node is only available if both [AI_CONFIG_IMPORT_MDL_HL1_READ_ANIMATIONS](#Configuration-properties) and [AI_CONFIG_IMPORT_MDL_HL1_READ_SEQUENCE_TRANSITIONS](#Configuration-properties) are true.*

The node **<MDL_sequence_transition_graph>** stores the sequence transition graph. Remember that the graph is implemented in the same way as an [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix). e.g If a graph has 5 nodes, then the adjacency matrix will have *5 x 5 => 25* elements.

Example using an array.

```cpp
// Get the sequence transition graph node.
auto sequence_transition_graph = scene->mRootNode->FindNode("<MDL_sequence_transition_graph>");

// Used for readability.
auto md = sequence_transition_graph->mMetaData;

int* transitions = new int[md->mNumProperties];
for (unsigned int i = 0; i < md->mNumProperties; ++i)
    md->Get(i, transitions[i]);

// Free memory...
```

Example using a matrix.

```cpp
// Get the sequence transition graph node.
auto md = scene->mRootNode->FindNode("<MDL_sequence_transition_graph>")->mMetaData;

// Get the number of nodes in the graph.
int num_transition_nodes;
scene->mRootNode->FindNode("<MDL_global_info>")->mMetaData->Get("NumTransitionNodes", num_transition_nodes);

int** transitions = new int*[num_transition_nodes];
for (int i = 0; i < num_transition_nodes; ++i) {
    transitions[i] = new int[num_transition_nodes];
    for (int j = 0; j < num_transition_nodes; ++j) {
        md->Get(i * num_transition_nodes + j, transitions[i][j]);
    }
}

// Free memory...
```

### Attachments node

*Note: This node is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_ATTACHMENTS](#Configuration-properties) is true.*

The node **<MDL_attachments>** stores each attachment.

Examples

```cpp
// Get the attachments node.
auto attachments = scene->mRootNode->FindNode("<MDL_attachments>");

// Get the first attachment.
auto first_attachment = attachments->mChildren[0];

// Read the position in local space.
aiVector3D position;
first_attachment->mMetaData->Get("Position", position);

// Read the attachment's bone node name.
aiString bone_name;
first_attachment->mMetaData->Get("Bone", bone_name);

// Get the attachment's bone node.
auto bone_node =  scene->mRootNode->FindNode("<MDL_bones>")->FindNode(bone_name);
```

### Hitboxes node

*Note: This node is only available if [AI_CONFIG_IMPORT_MDL_HL1_READ_HITBOXES](#Configuration-properties) is true.*

The node **<MDL_hitboxes>** stores each hitbox.

Examples

```cpp
// Get the hitboxes node.
auto hitboxes = scene->mRootNode->FindNode("<MDL_hitboxes>");

// Get the first hitbox.
auto first_hitbox = hitboxes->mChildren[0];

// Read the hitbox's bone node name.
aiString bone_name;
first_hitbox->mMetaData->Get("Bone", bone_name);

// Get the hitbox's bone node.
auto bone_node =  scene->mRootNode->FindNode("<MDL_bones>")->FindNode(bone_name);

// Read the hit group.
// See the Half-Life SDK for more info.
int hitgroup;
first_hitbox->mMetaData->Get("HitGroup", hitgroup);

// Read the hitbox's min and max extents.
aiVector3D bbmin, bbmax;
first_hitbox->mMetaData->Get("BBMin", bbmin);
first_hitbox->mMetaData->Get("BBMax", bbmax);
```