**Some of these attributes may return None due to missing data in the DMR. If a value returns None, it's the equivalent of being unknown.**  

`make`  
**Description:** The make/manufacturer of the vehicle  
**Return type:** String  

`model`  
**Description:** The vehicle model, if the vehicle were to be a Suzuki Swift, then the model would be "Swift"  
**Return type:** String  

`variant`  
**Description:** This is the variant of the model, a VW Golf GTI, would have the GTI variation of the Golf model.  
**Return type:** String  

`color` or `colour`  
**Description:** The color of the vehicle, typically None.  
**Return type:** String  

`total_weight`  
**Description:** The maximum weight the vehicle can be when fully loaded, value is in KG.  
**Return type:** Integer  

`vin`  
**Description:** The vehicles VIN.  
**Return type:** String  

`last_update`  
**Description:** The last vehicle update, this could be the latest re-registration.  
**Return type:** Datetime  

`registration_number`  
**Description:** The vehicles license plate.  
**Return type:** String  

`first_registration`  
**Description:** The date where the vehicle was first registered.  
**Return type:** Datetime  

`type`  
**Description:** The type of vehicle, this could be "Personbil".  
**Return type:** String  

`use`  
**Description:** The usage of the vehicle. This could be "Godstransport privat/erhverv" if it's a work vehicle or "Privat personkørsel" if it's a personal vehicle.  
**Return type:** String  

`model_year`  
**Description:** The model year of the vehicle.  
**Return type:** String  

`vehicle_weight`  
**Description:** The weight of the vehicle. The value returned is in KG.  
**Return type:** Integer  

`propulsion`  
**Description:** The type "Fuel" needed to use the vehicle, this could return "Benzin", "Brint", "Diesel" or "El".  
**Return type:** String  

`tow_bar`  
**Description:** If the vehicle has a tow bar.  
**Return type:** Boolean  

`fuel_consumption`  
**Description:** The fuel consumption of the vehicle, the value can be km/L if the vehicle runs on Benzin or Diesel. If the vehicle is a Plug-In hybrid, then this and "electric_consumption" will return a value.  
**Return type:** Float  

`electricity_consumption`  
**Description:** The electric consumption of the vehicle, the value can be Wh/km. If the vehicle is a Plug-In hybrid, then this and "fuel_consumption" will return a value.  
**Return type:** Float  

`cylinders`  
**Description:** The amount of cylinders the vehicle has. A return value of None doesn't necessarily mean that the vehicle has no cylinders.  
**Return type:** Integer  

`plugin_hybrid`  
**Description:** If the vehicle is a Plug-In hybrid.  
**Return type:** Boolean  

`electric_range`  
**Description:** The electric range of the vehicle, value is in km.  
**Return type:** Float  


`battery_capacity`  
**Description:** The battery capacity of the vehicle, value is in kWh.  
**Return type:** Float  

`particle_filter`  
**Description:** If the vehicle has a particle filter.  
**Return type:** Boolean  

`doors`  
**Description:** The amount of doors the vehicle has.  
**Return type:** Integer  

`vehicle_id`  
**Description:** The vehicle ID in the DMR system, it is probably a randomly generated ID by DMR.  
**Return type:** Integer  

`body_type`  
**Description:** The body type of the vehicle, it can be fx "Stationcar".  
**Return type:** String  