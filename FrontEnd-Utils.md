# alert

Pop up a alert box with a confirmation button

```javascript
alert(content, title, icon, backdrop)
```

## params

1. content:
   - type: string
   - default: undefined
   - description: title of alert box
2. title:
   - type: string
   - default: "Notice"
   - description: content of alert box
3. icon:
   - type: string
   - default: "information-outline"
   - description: the class name of the alert box's icon
4. backdrop:
   - type: string | boolean
   - default: "static"
   - description: enable box close

## example

```javascript
alert('content','title','information-outline',true)
```

## explanation

None

## Availability

Accessible since 0.2.3

# confirm

Pop up a confirm box with done&deny button

```javascript
confirm({content , title , icon, backdrop},callback)
```

1. content:
   - type: string
   - default: undefined
   - description: title of alert box
2. title:
   - type: string
   - default: "Notice"
   - description: content of alert box
3. icon:
   - type: string
   - default: "information-outline"
   - description: the class name of the alert box's icon
4. backdrop:
   - type: string | boolean
   - default: "static"
   - description: enable box close
5. callback:
   - type: function
   - default: function(deny){}
   - description: being evoked after click button

## example

```javascript
confirm({content:'content',title:'title',icon:'information-outline',backdrop:true},function(deny){
	if(deny){
		console.log('deny');
	}
	else{
		console.log('done');
	}
})
```

## explanation

None

## Availability

Accessible since 0.2.3

# prompt

Pop up a prompt box with done&deny button

```javascript
prompt({content , title ,placeholder, value , icon, backdrop},callback)
```

1. content:
   - type: string
   - default: undefined
   - description: title of alert box
2. title:
   - type: string
   - default: "Notice"
   - description: content of alert box
3. placeholder:
   - type: string
   - default: undefined
   - description: the placeholder of input
4. value:
   - type: string
   - default: undefined
   - description: the value of input
5. icon:
   - type: string
   - default: "information-outline"
   - description: the class name of the alert box's icon
6. backdrop:
   - type: string | boolean
   - default: "static"
   - description: enable box close
7. callback:
   - type: function(deny,text){}
   - default: function(deny,text){}
   - description: being evoked after click button

## example

```javascript
prompt({content:'write down you name',title:'name',
placeholder:"input you name",icon:'information-outline',backdrop:true},function(deny,text){
	if(!deny){
		console.log(`you are ${text},done`)
	}
	else{
		console.log(`you are ${text},deny`)
	}
})

```

## explanation

function `cancel` has not been used
param text is the value of the input component

## Availability

Accessible since 0.2.3