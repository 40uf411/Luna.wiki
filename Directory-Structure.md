# **Directory Structure**
## Introduction

The default Luna application structure is intended to provide a great starting point for both large and small applications. Of course, you are free to organize your application however you like. Luna imposes almost no restrictions on where any given class is located - as long as Composer can autoload the class.

## directories

```
	/
	|-App
		|-auth
		|-commands
		|-controllers
		|-middleware
		|-models
		\-validators
	|-Config
		|-core
		|-lib
		\-services
	|-Public
		\-assets
			|-css
			|-html
			\-js
	|-Resources
		|-lang
		\-views
			\-twing
	|-src
		|-config
		|-core
		|-helpers
		|-lib
			|-Andromeda
			|-Factory
			\-Ophelia
		\-services
			|-Cli
			|-Cookie
			|-Crypt
			|-Database
			|-Errors_Handler
			|-Http
			|-Log
			|-Router
			|-Schedule
			|-Session
			|-Storage
			|-Stream
			|-Timer
			\-View
	|-Storage 
		|-disks
		\-framework
	|-Test
	\-Vendore
```