## Object User

Attributes:

```java
public class User {
    public boolean isAdmin;
    public byte accessLevel;
    public short type;
    public int currentBalance;
    public long totalPoint;
    public char initial;
    public float avgBalance;
    public double avgPoint;
    @PikoFixedLength(6) public String zipcode;
    @PikoString('\n') public String address;
    @PikoString public String name;
}
```

Default Values:

```java
    public void setByDefaultValue() {
        this.isAdmin = true;
        this.accessLevel = 0x12;
        this.type = 41;
        this.currentBalance = 123431;
        this.totalPoint = 123456789098L;
        this.initial = 'c';
        this.avgBalance = 2.5f;
        this.avgPoint = 203040.50607D;
        this.zipcode= "123456";
        this.address = "Bandung Kota";
        this.name = "Garuda Wisnu Kencana";
    }
```

Empty Value:

```java
    public void setByEmptyValue() {
        this.isAdmin = false;
        this.accessLevel = 0;
        this.type = 0;
        this.currentBalance = 0;
        this.totalPoint = 0;
        this.initial = 0;
        this.avgBalance = 0;
        this.avgPoint = 0;
        this.zipcode= "";
        this.address = null;
        this.name = null;
    }
```

Piko Contract:

```
============================
User
============================
Index | Description
    0 | isAdmin (boolean) 
    1 | accessLevel (byte)
    2 | type (short) 
    3 | currentBalance (integer) 
    4 | totalPoint (long) 
    5 | initial (char) 
    6 | avgBalance (float) 
    7 | avgPoint (double) 
    8 | zipcode (fixed length=6) 
    9 | address (termination=000a) 
   10 | name (termination=0000) 
============================
Total Index : 11 bit -> 2 bytes
```

## Test Length

Data| Default Value | Empty Value
--- | :---: | :---:
JSONObject | 221 bytes | 129 bytes
Piko | 71 bytes | 2 bytes 
Improvement | 67.9% | 98.5%

## Parse methods

```java
public void fromJsonObject(String jsonObject) throws JSONException {
        JSONObject j = new JSONObject(jsonObject);
        this.isAdmin = j.getBoolean("isAdmin");
        this.accessLevel = (byte) j.getInt("accessLevel");
        this.type = (short) j.getInt("type");
        this.currentBalance = j.getInt("currentBalance");
        this.totalPoint = j.getLong("totalPoint");
        this.initial = (char) j.getInt("initial");
        this.avgBalance = (float) j.getDouble("avgBalance");
        this.avgPoint = j.getDouble("avgPoint");
        this.zipcode = j.has("zipcode") ? j.getString("zipcode") : "";
        this.address = j.has("address") ? j.getString("address") : null;
        this.name = j.has("name") ? j.getString("name") : null;
    }
```

```java
public void fromPiko(Piko piko) {
        isAdmin = piko.readNextBoolean();
        accessLevel = piko.readNextByte();
        type = piko.readNextShort();
        currentBalance = piko.readNextInt();
        totalPoint = piko.readNextLong();
        initial = piko.readNextChar();
        avgBalance = piko.readNextFloat();
        avgPoint = piko.readNextDouble();
        zipcode = piko.readNextFixedString(6);
        address = piko.readNextString('\n');
        name = piko.readNextString();
    }
```

## Test parse duration

```java
for (int i = 0; i < 1000; i++) {
    user.fromJsonObject(jsonRepresentation); // JSONObject
    user.fromPiko(new Piko(pikoRepresentation, pikoParserBlueprint)); // Piko
}
```

Data| Default Value | Empty Value
--- | :---: | :---:
JSONObject | 71 ~ 125 ms | 52 ~ 90 ms
Piko | 70 ~ 80 ms | 29 ~ 37 ms
Improvement | 0 ~ 35 % | 35 ~ 67%