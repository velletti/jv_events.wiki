See Configuration/typoScript/constants.txt for the latest settings

add this to your own Constants 

	`plugin.tx_jvevents_events.settings {
		# change this setting to 1 after everything works
		checkInstallation = 0

		#IF FlexForm of List Plugin is empty, overwrite it with this value
		detailPidDefault = 12

		# set this setting in Case of Problems :
		# 1 is normal debug output (see Templates and Partials),
		# 2 shows  DB sql Query (do not use on LIVE!)
		debug = 0
		register {
			senderName = Your Domain/Company Name
			senderEmail = your@domain.org

			termsOfUsePid = 0 
			privacyPid = 0

			allowedCountrys = DE,AT,CH
			requiredFields {

				# you should have at lease firstName,lastName,privacy,hotprice and email if you send out emails
				# Privacy is for legal issues, hotprice is to use the invisible "honeypot" field to avoid against bots
				1Allplan = gender,firstName,lastName,phone,email,privacy,hotprice
				2Megra = gender,firstName,lastName,city,phone,email,privacy,hotprice

			}
		}

	}`