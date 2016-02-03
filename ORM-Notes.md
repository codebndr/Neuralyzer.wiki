#### FirmwareConfig

* id
* Owner
* HexFileUrl
* BoardUploadConfig
* IP Programmer (NULLABLE) (all options + user selectable)
* Serial Port Auto Detection
* Button Name
* Iframe Options
	* width
	* height
	* background/style
* UniqueUrl


#### User
* id
* username
* email
* password
* tier
* number of flashes this month (total)
* number of flashes this month (sucessful)
* number of flashes this month (failed)

#### Tiers

* id
* tier name
* description
* price
* number of successful flashes
* tier image (path/url)?

#### Logs/Analytics

* id
* owner/user
* log type
* human readable log type (description)
* timestamp
* IP
* session
* hasPreviousSession (down the road)
* Browser/OS (NULLABLE)
* metadata
