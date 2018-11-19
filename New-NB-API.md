# New NB API

**Goals**
- there should be common way for configuring SB plugins (VPP, Linux, ...)
- all types should be registered from model packages to avoid need to change NB API


## Model
- represents northbound data models
- has two fields: key, value
- models package defines protobuf definition for model,
  generalizing any specifics of data in some model

**Key**
- composed of several parts, e.g. `vpp/config/v1/interfaces/memif1`
  * `v1` - model version
  * `config` - model data class (config, status, error, ?)
  * `vpp` - module?, group of models
  * `interfaces` - model type
  * `memif1` - model instance label

**Value**
- proto message marshalled to any field
- wrapping it with any provides decoupling of key and model,
  and not needing for classification


##