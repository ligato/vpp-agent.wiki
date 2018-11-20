*Goals*
- there should be common way for defining NB API for all plugins (VPP, Linux, ...)
- extending NB API with new plugins shouldn't need to do any modification of existing code
- ~all types should be registered from the generated packages to 
  avoid changing the NB API for each new feature/plugin~
  not needed now, it's enough to have proto register the types

## Proposal

Introducing `Model` type that can wrap any protobuf message along with model key in generic _Model_ definition. 

## Model
- represents NB data models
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