UMUD is a text based multi user dungeon. Traditional MUDS feature hard coded game content and UMUD differentiates itself by seeking only to describe a component model and accompanying data sets and giving those tools to the players to create their own world.

## Entities

An entity defines an object in UMUD, there are two distinct types of entity: plain entities and entity instances. An entity is akin to the design for building a particular object, where the entity instance is the real life example of that design. An entity describes the components attached to the entity and their configuration, while an entity instance references the entity used to describe it and the internal state of 

## Component Model

Components define individual models that can be applied to Entities to add functionality and capacity to them. Components can have an internal state, define their own database schemas, and subscribe to and send events.

### Internal State

When components are generated on an entity instance there is an internal state associated with it that is either generated for new instances or loaded from the database when

### Database Schemas

### Events

