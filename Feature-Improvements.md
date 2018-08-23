ToggleAll button not functioning as expected. This was due to CSS error which were adjusted as follows.

###### Original CSS
```
//Width and height not correct
.toggle-all {
	width: 1px;
	height: 1px;
	border: none; 
	opacity: 0;
	position: absolute;
	right: 100%;
	bottom: 100%;
}

.toggle-all {
	width: 60px;
	height: 34px;
	font-size: 0;
	position: absolute;
	top: -52px;
	left: -13px;
	-webkit-transform: rotate(90deg);
	transform: rotate(90deg);
}

//+ label code not required
.toggle-all + label:before {
	content: '❯';
	font-size: 22px;
	color: #e6e6e6;
	padding: 10px 27px 10px 27px;
}

//+ label code not required
.toggle-all:checked + label:before {
	color: #737373;
}
```
###### Ammended CSS
```
//Width and height at correct size
.toggle-all {
	position: absolute;
	top: -55px;
	left: -12px;
	width: 60px;
	height: 34px;
	text-align: center;
	border: none; /* Mobile Safari */
	-webkit-transform: rotate(90deg);
	transform: rotate(90deg);
	-webkit-appearance: none;
}

.toggle-all:before {
	content: '❯';
	font-size: 22px;
	color: #e6e6e6;
	padding: 10px 27px 10px 27px;
}

.toggle-all:checked:before {
	color: #737373;
}

.todo-list {
	margin: 0;
	padding: 0;
	list-style: none;
}
```