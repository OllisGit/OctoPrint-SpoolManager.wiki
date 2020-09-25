## Datamodel
### Adjust the model

* Master records have a common subset of fields for maintenance issues:
  * record_id: id is unique within table **Olli: Difference between database_id or Id?**
  * active: deletions change to 0 for inactive state due to foreign keys. **Olli: Do we really need this?**
  * version: simply incremented on updates
  * updated: last Update
  * created: record created on
  * originator: could be user, function, print model or other (internal) explanatory short text **Olli: Do we really need this?**

* Journal/History tables are missing some of the before mentioned as they are only being created (and deleted when the master records goes away)
**Olli: Unclear**
  * no version
  *  no updated
* Fields which could be easily computed are not meant for storage (like f.e. percent values)
* Note especially for the external tables as they could be extended:
  * talk to development before implementing ;)
  * use a prefix to the variable name like own_ (example own_myfield) as the named content could be overwritten in future development **Olli: Who do mean? From my perpective the "spo_tabels" were tottaly controlled by the plugin, additional columns were "enemies" **
  * be careful with foreign keys as they could break things

***

Status: Draft - convert existing data to common DB systems

@@@@@@ continue @@@@@@
### Vendor specific
```python
# Lieferant
class SpoolVendor(BaseModel):
    vendor_id = AutoField() **Olli: database_id?**
    active = BooleanField(default=1) **Olli: see above?**
    version = SmallIntegerField(null=True)
    vendor = FixedCharField(max_length=45,unique=True) # was purchasedFrom
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    originator = FixedCharField(null=True,max_length=16)
    updated = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```
### Brand specific
```python
# Hersteller
class SpoolBrand(BaseModel):
    brand_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerField(null=True)
    brandName = FixedCharField(max_length=45,unique=True)
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    originator = FixedCharField(null=True,max_length=16)
    updated = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```
### Filament type specific
```python
# Filamentart (auch Template)
class SpoolFilament(BaseModel):
    filament_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerField(null=True)
    material = FixedCharField(max_length=12,null=True,index=True)
    density = FloatField(null=True)
    diameter = FloatField(null=True)
    diameterTolerance = FloatField(null=True) # since V3
    # in g
    totalWeight = FloatField(null=True)
    spoolWeight = FloatField(null=True) # since V3
    # in mm
    totalLength = IntegerField(null=True) # since V3
    # Temperature
    temperature = IntegerField(null=True)
    bedTemperature = IntegerField(null=True) # since V3
    encloserTemperature = IntegerField(null=True) # since V3
    cost = FloatField(null=True) # might get lost in future
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    originator = FixedCharField(null=True,max_length=16)
    updated = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```
### Spool specific (preset comes from SpoolFilament)
```python
# Filament Rolle
class Spool(BaseModel):
    spool_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerField(null=True)
    vendor_id = ForeignKeyField(SpoolVendor,on_delete='RESTRICT',on_update='NO ACTION')
    brand_id = ForeignKeyField(SpoolBrand,on_delete='RESTRICT',on_update='NO ACTION')
    filament_id = ForeignKeyField(SpoolFilament,on_delete='RESTRICT',on_update='NO ACTION')
    displayName = FixedCharField(max_length=64,unique=True)
    colorName = FixedCharField(max_length=24,null=True,index=True)
    color = FixedCharField(max_length=12,null=True)
    labels = TextField(null=True)
    density = FloatField(null=True)
    diameter = FloatField(null=True)
    diameterTolerance = FloatField(null=True) # since V3
    flowRateCompensation = IntegerField(null=True) #since V3
    # in g
    spoolWeight = FloatField(null=True) # since V3
    totalWeight = FloatField(null=True)
    usedWeight = FloatField(null=True)
    remainingWeight = FloatField(null=True,index=True)
    # in mm
    totalLength = IntegerField(null=True) # since V3
    usedLength = IntegerField(null=True)
    remainingLength = FloatField(null=True,index=True)
    # Temperature
    temperature = IntegerField(null=True)
    bedTemperature = IntegerField(null=True) # since V3
    encloserTemperature = IntegerField(null=True) # since V3
    # Bar or QR Code
    code = FixedCharField(max_length=128,null=True)
    firstUse = DateTimeField(null=True,index=True)
    lastUse = DateTimeField(null=True,index=True)
    purchasedOn = DateField(null=True)
    cost = FloatField(null=True)
    costUnit = FixedCharField(max_length=12,null=True)    # deprecated needs to be removed, value should be used from pluginSettings
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    spoolStorageLocation = FixedCharField(max_length=64,default='offline') # mounted on printer(name) or offline
    originator = FixedCharField(null=True,max_length=16)
    updated = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```
Rules:
* spoolStorageLocation: Should be a Printer device name taken from settings, if selected.

### Consumption specific
```python
# Rollen Historie
class SpoolHistory(BaseModel):
    consum_id = AutoField()
    spool_id = ForeignKeyField(Spool,on_delete='CASCADE',on_update='NO ACTION')
    spoolStorageLocation = FixedCharField(max_length=64,null=True)
    flowRateCompensation = IntegerField(null=True) #since V3
    # in g
    usedWeight = FloatField(null=True)
    usedLength = FloatField(null=True)
    originator = FixedCharField(null=True,max_length=16)
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```