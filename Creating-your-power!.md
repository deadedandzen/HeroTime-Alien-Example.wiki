okay the first step in creating a custom alien is to make your custom power!

in the data folder make a namespace called grave.htaliens then from their your normal superpower folder (data/grave.htaliens/palladium/powers/[AlienName].json)

![image](https://github.com/user-attachments/assets/22637c11-894f-4b0a-ac1e-314a0214afcf)

in this example pack is a template of the bare minimum a power needs (as well as a single ability cos i was bored) so feel free to swipe all you need from there!

for general help with creating powers themselves use [The palladium wiki](https://docs.threetag.net/docs/intro/) and [discord](https://discord.com/invite/GATzmppJms)

the only ability from the Example pack that is an absolute must have is:
```
"omniMenu": {
	"type": "palladium:command",
	"icon": "#grave.ht:proto/proto_codes",
	"title": {"translate":"ability.grave.ht.omnitrix.openmenu","bold":true,"color":"#ffffff"},
	"bar_color": "light_gray",
	"hidden": true,
	"hidden_in_bar": false,
	"list_index": 4,
	"commands": ["tag @s add grave.omni.menu"],
	"conditions":{
		"enabling":[
			{
				"type": "palladium:action",
				"cooldown": 1,
				"key_type": "key_bind",
				"needs_empty_hand": false,
				"allow_scrolling_when_crouching": true
			}
		],
		"unlocking":[
			{
				"type": "palladium:not",
				"conditions": [{
					"type": "palladium:has_tag",
					"tag": "grave.omni.menu"
				}]
			},
			{
				"type": "palladium:has_tag",
				"tag": "grave.omni.user"
			}
		]
	}
}
``` 