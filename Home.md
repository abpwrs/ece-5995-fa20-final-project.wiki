# MongoDB Initial Data (from naive import)

### COVID Colleges
```javascript
db.covid_colleges.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d566aec532acb3e1164"),
	"date" : "2020-11-19",
	"state" : "Alabama",
	"county" : "Madison",
	"city" : "Huntsville",
	"ipeds_id" : 100654,
	"college" : "Alabama A&M University",
	"cases" : 41,
	"notes" : ""
}
```

### COVID Excess Deaths
```javascript
db.covid_excess_deaths.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d56d1a81a226a5c155b"),
	"country" : "Israel",
	"placename" : "",
	"frequency" : "weekly",
	"start_date" : "2020-02-17",
	"end_date" : "2020-02-23",
	"year" : 2020,
	"month" : 2,
	"week" : 8,
	"deaths" : 988,
	"expected_deaths" : 1011,
	"excess_deaths" : -23,
	"baseline" : "2015-2019 historical data"
}
```

### COVID US
```javascript
db.covid_us.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d565ebdff556a2facf2"),
	"date" : "2020-01-28",
	"cases" : 5,
	"deaths" : 0
}
```

### COVID US States
```javascript
db.covid_us_states.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d5c060f4b7f31ab6e72"),
	"date" : "2020-01-25",
	"state" : "Washington",
	"fips" : 53,
	"cases" : 1,
	"deaths" : 0
}
```

### COVID US Counties
```javascript
db.covid_us_counties.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d5644b4b126f077d797"),
	"date" : "2020-01-22",
	"county" : "Snohomish",
	"state" : "Washington",
	"fips" : 53061,
	"cases" : 1,
	"deaths" : 0
}
```

### Zips (Population Data)
```javascript
db.zips.findOne()
```
```json
{
	"_id" : "01012",
	"city" : "CHESTERFIELD",
	"loc" : [
		-72.833309,
		42.38167
	],
	"pop" : 177,
	"state" : "MA"
}
```

### Zipcodes to FIPS Mapping
```javascript
db.zips2fips.findOne()
```
```json
{
	"_id" : ObjectId("5fcc1d5c025b536f831abca6"),
	"ZIP" : 36066,
	"COUNTYNAME" : "Autauga County",
	"STATE" : "AL",
	"STCOUNTYFP" : 1001,
	"CLASSFP" : "H1"
}
```

