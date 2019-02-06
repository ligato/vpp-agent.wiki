## Model

## Spec
- describes model using:
  - `module` (for grouping models)
  - `version` (for versioning value)
  - `type` (for recognizing kind)

## Instance
- may have attributes defined
  - these could be derived from **actual config** or **runtime state**

- instance data is organized into 3 types:
  - Config
  - State
  - Metrics

**Config**

- **Intended Config** (specific `proto.Message` registered with model) 
  - defined by NB, read-only by agent
  - in KVDB stored under key `config/<PREFIX>/<NAME>`
- **Custom Metadata** (`map[string][]interface{}`) 
  - defined by NB, used to organize and categorize objects
  - in KVDB stored as proto extension inside value for `intended config`

**State**

- **Instance Status** (enum `InstanceStatus`)
  - each resource instance must have status defined
  - determined by scheduler during transactions
- **Actual Config** (specific `proto.Message` registered with model)
  - from SB when updated by Retrieve
  - or by scheduler (using NB data) after successful _Create/Update/Delete_
   (this can optionally be avoided if we call Retrieve after any change)
  - in KVDB stored under key `status/<PREFIX>/<NAME>` as field
- **Runtime State** (specific `proto.Message`? or common `RuntimeState`)  
  - from SB, updated by CRUD
  - or via SB notifications

**Metrics**

- **Collected Stats** (`CollectedStats`)
  - statistics collected from SB
