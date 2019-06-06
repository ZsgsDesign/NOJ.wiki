# alert
Pop up a alert box with a confirmation button
```javascript
alert(content, title, icon, backdrop)
```
## params
1. content:
   * type: string
   * default: undefined
   * description: title of alert box
2. title:
   * type: string
   * default: "Notice"
   * description: content of alert box
3. icon:
   * type: string
   * default: "information-outline"
   * description: the class name of the alert box's icon
4. backdrop:
   * type: string | boolean
   * default: "static"
   * description: enable box close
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
confirm(content , title , cbObj , icon, backdrop)
```
1. content:
   * type: string
   * default: undefined
   * description: title of alert box
2. title:
   * type: string
   * default: "Notice"
   * description: content of alert box
3. cbObj:
   * type: object
   * default: {done:function(){},deny:function(){},cancel:function(){}}
   * description: function `done`,`deny`,`cancel` will be evoked in specific occasion 
   * remark: function `cancel` has not been used
4. icon:
   * type: string
   * default: "information-outline"
   * description: the class name of the alert box's icon
5. backdrop:
   * type: string | boolean
   * default: "static"
   * description: enable box close
## example

```javascript
confirm('content','title',{
	deny:function(){
		console.log('deny')
	},
	done:function(){
		console.log('done')
	}
},'information-outline',true)
```
## explanation

function `cancel` has not been used

## Availability

Accessible since 0.2.3

# prompt
Pop up a prompt box with done&deny button
```javascript
prompt(content , title , cbObj ,inputConfig , icon, backdrop)
```
1. content:
   * type: string
   * default: undefined
   * description: title of alert box
2. title:
   * type: string
   * default: "Notice"
   * description: content of alert box
3. cbObj:
   * type: object
   * default: {done:function(text){},deny:function(text){},cancel:function(text){}}
   * description: function `done`,`deny`,`cancel` will be evoked in specific occasion , param text is the value of the input component
   * remark: function `cancel` has not been used
5. inputConfig:
   * type: object
   * default: {placeholder:undefined,value:undefined}
   * description: the placeholder&value of input
6. icon:
   * type: string
   * default: "information-outline"
   * description: the class name of the alert box's icon
7. backdrop:
   * type: string | boolean
   * default: "static"
   * description: enable box close
## example

```javascript
prompt('write down you name','name',{
	deny:function(text){
		console.log(`you are ${text},done`)
	},
	done:function(text){
		console.log(`you are ${text},deny`)
	}
},{
	placeholder:"input you name"
},'information-outline',true)
```
## explanation

function `cancel` has not been used
param text is the value of the input component

## Availability

Accessible since 0.2.3