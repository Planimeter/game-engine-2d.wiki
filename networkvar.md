networkvar
==========

Network Variable class

**networkvars** are the primary mechanism through which Grid replicates
[`entity`](entity) state across ENet. Network variables are not created
directly, but instead created by entities through the usage of networkvar
methods.

Entity methods
--------------

**Constructors**

*Note: For usage in entity constructors only.*

* [`entity:networkBoolean()`](entity.networkBoolean)
* [`entity:networkNumber()`](entity.networkNumber)
* [`entity:networkString()`](entity.networkString)
* [`entity:networkVector()`](entity.networkVector)
* [`entity:networkEntity()`](entity.networkEntity)

**Accessors**

* [`entity:setNetworkVar()`](entity.setNetworkVar)
* [`entity:getNetworkVar()`](entity.getNetworkVar)

**Callbacks**
* [`entity:onNetworkVarChanged()`](entity.onNetworkVarChanged)
* [`entity:onNetworkVarReceived()`](entity.onNetworkVarReceived)

Constructor
-----------

* [`networkvar()`](networkvar.networkvar)

Methods
-------

* [`networkvar:getName()`](networkvar.getName)
* [`networkvar:getValue()`](networkvar.getValue)
* [`networkvar:setName()`](networkvar.setName)
* [`networkvar:setValue()`](networkvar.setValue)

Callbacks
---------

* [`networkvar:onValueChanged()`](networkvar.onValueChanged)
