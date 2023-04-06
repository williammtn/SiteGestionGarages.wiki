Le schéma ci-dessous utilise la [Syntaxe planuml](https://plantuml.com/fr/class-diagram)

```plantuml
@startuml

class User {
   id : Integer
   role : Integer
   name : String
   firstname : String
   mail : String
   password : String
   phone : String
}

class Garage {
   id : Integer
   name : String
   mechanical : Boolean
   bodywork : Boolean
   address : String
   zipcode: String
   city : String
   opening : DateTime
   closing : DateTime
   user_id : Integer
}

class Benefits {
  id : Integer
  name : String
  type : String
  duration : time
  garage_id : Integer
}  

class Disponibilities {
  id : Integer
  garage_id : Integer
  date : Date
  start_hour : Time
  end_hour : Time
  available : Boolean
}

class Appointment {
  id : Integer
  user_id : Integer
  garage_id : Integer
  disponibility_id : Integer
  benefits_id : Integer
}

User  "0,N" -up- "1,1" Appointment
Garage  "0,N" -up- "1,1" Appointment
Garage  "1,N" -up- "1,1" Benefits
User  "0,1" -up- "1,1" Garage
Benefits "0,N" -up- "1,N" Appointment
Disponibilities "1,1" -up- "0,N" Garage
```