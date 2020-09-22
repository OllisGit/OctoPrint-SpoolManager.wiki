## Datamodel
### Adjust the model

    Add "version" column. Type "integer". Timestamp for updated not usefull, because each OP-Server could be a differnt clock
        Add addition columns for other features (not relevant for external DB), see Issue tracker:
            tolerance, type: float
            flowRateCompensation, type: integer
            bedTemperature, type: integer
            enclosureTemperature: type: integer
    Add "spoolStorageLocation": String
    OP instance name, really needed?

### Vendor specific

```python
# Lieferant
class SpoolVendor(BaseModel):
    vendor_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerfield()
    vendor = FixedCharField(max_length=45,unique=True) # was purchasedFrom
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    updater = FixedCharField(max_length=16)
    updated = TimestampField(resolution=4,default=datetime.datetime.now)
    created = DateTimeField(constraints=[SQL('DEFAULT CURRENT_TIMESTAMP')])
```
### Brand specific
```python
# Hersteller
class SpoolBrand(BaseModel):
    brand_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerfield()
    brandName = FixedCharField(max_length=45,unique=True)
    noteText = TextField(null=True)
    noteDeltaFormat = TextField(null=True)
    noteHtml = TextField(null=True)
    updater = FixedCharField(max_length=16)
    updated = TimestampField(resolution=4,default=datetime.datetime.now)
    created = DateTimeField(default=datetime.datetime.now)
```
### Filamentgruppe
```python
# Filamentart (auch Template)
class SpoolFilament(BaseModel):
    filament_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerfield()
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
    updater = FixedCharField(max_length=16)
    updated = TimestampField(resolution=4,default=datetime.datetime.now)
    created = DateTimeField(default=datetime.datetime.now)
```
### Spool specific (preset comes from SpoolFilament)
```python
# Filament Rolle
class Spool(BaseModel):
    spool_id = AutoField()
    active = BooleanField(default=1)
    version = SmallIntegerfield()
    vendor_id = ForeignKeyField(SpoolVendor,on_delete='RESTRICT',on_update='NO ACTION')
    brand_id = ForeignKeyField(SpoolBrand,on_delete='RESTRICT',on_update='NO ACTION')
    filament_id = ForeignKeyField(SpoolFilament,on_delete='RESTRICT',on_update='NO ACTION')
    displayName = FixedCharField(max_length=64,null=True,index=True)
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
    storedOn = FixedCharField(max_length=64,default='offline') # mounted on printer(name) or offline
    updater = FixedCharField(max_length=16)
    updated = TimestampField(resolution=4,default=datetime.datetime.now)
    created = DateTimeField(default=datetime.datetime.now)
```
### Consumption specific
```python
# Rollen Historie
class SpoolHistory(BaseModel):
    consum_id = AutoField()
    spool_id = ForeignKeyField(Spool,on_delete='CASCADE',on_update='NO ACTION')
    storedOn = FixedCharField(max_length=64,null=True)
    flowRateCompensation = IntegerField(null=True) #since V3
    # in g
    usedWeight = FloatField(null=True)
    usedLength = FloatField(null=True)

    updater = FixedCharField(max_length=16)
    updated = TimestampField(resolution=4,default=datetime.datetime.now)
    created = DateTimeField(default=datetime.datetime.now)
```