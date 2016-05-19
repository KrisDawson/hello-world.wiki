# Element notes plugin

Okay this plugin doesn't actually *require* the dynamic form engine but let's face it most of you will start using it there first.

##### Related JS libraries
* fwk.core.js *(required)*
* fwk.elementnotes.js *(required)*

# .fwkElementNotes (formContainerSelector, options)

**Description:** Finds all elements in the container(s) specified by the jquery selector and looks for ones configured to require notes (data-fwknote, although this can be changed). Adds the content of the note attribute to the element located.

## Extending an existing form with notes

Notes can currently be added to elements on the form using data- attributes on either the form XML or the response XML. Even the attribute can be customized but for this example we'll use the default attribute (data-fwknote) and add a note to a section and a label.

##### XML
```xml
<Form>
	<Pages>
		<Page>
			<Sections>
				<Section GUID="favouritesection" data-fwknote="I am a note about your favourite section">
					<Label>This section is just...well it's just the best</Label>
					<Row>
						<Cell>
							<Field GUID="numericfield1" Type="Numeric" data-fwknote="Fine. Here's your note">
								<Label>I want a note too</Label>
							</Field>
						</Cell>
					</Row>
				</Section>
			</Sections>
		</Page>
	</Pages>
	<Lists>
	</Lists>
</Form>
```

##### JavaScript
*We're assuming here that this code will be called when your dynamic form and sub forms have finished initializing*
```javascript
$.fn.fwkElementNotes("#FormContainer", {}); //where #FormContainer is the selector to your root container for the form
```

## That...is not helpful, how can I adjust the styles??
Yeah yeah, alright so that just appends text onto the element which with the dynamic forms is likely the wrapper so you get a bunch of junk at the bottom of your page. So, let's step through a few things you'll want to do and how to set the options to make it happen. We're all in JS for this.

##### Choosing which element to add the note to
Okay, so let's add the default configuration for notes to our call. We'll set two options that control whether the note is appended or prepended and a selector that tells it which element in the container it should put the note in. Don't worry, there's another sample that lets you change the child based on what the note was on (field/section). In this case the fieldset used by sections won't match the selector we added so the plugin will fall back to pushing the note in the container, for a field however it will find the label and put the note inside.

```javascript
$.fn.fwkElementNotes("#FormContainer", {
	DefaultConfig: {
		Prepend: true,
		AddNoteToElementSelector: "label"
	}
});
```

#### Using a different configuration based on the element the note is attached to
This is where things can get crazy, we're going to add a ConfigBySelector property to our options. This is a JSON object with selector:config pairs. Two things to note, one the selectors are **top** down so put your most specific ones at the top and two the values from the default config will be used if you don't override them so you can only specify the parts you care about. And a third note, if a selector isn't matched the default config is used.

Okay so in this sample we'll push the note for sections into the legend (label) of the fieldset and to show how complex you can make things we'll put another selector in just for fun.

```javascript
$.fn.fwkElementNotes("#FormContainer", {
	DefaultConfig: {
		Prepend: true,
		AddNoteToElementSelector: "label"
	},
	ConfigBySelector: {
		"fieldset [data-helloworld]": { // I won't be hit unless you put data-helloworld on a section in the XML!
			Prepend: false,
			AddNoteToElementSelector: "legend"
		},
		"fieldset": {
			AddNoteToElementSelector: "legend"
		}
	}
});
```
#### Override the rendering of the note
I didn't even wait to be asked this time, that's how much I knew we'd want this feature. There's a few ways to do this but we'll stick to the simplest implementation for this example. We'll override the template both for the default and fieldset configs, for the fieldset config we'll push the note content into a child in the template using a selector (since as you surmised if we had nested elements the plugin would by default push the content into the parent it found).

```javascript
$.fn.fwkElementNotes("#FormContainer", {
	DefaultConfig: {
		Prepend: true,
		AddNoteToElementSelector: "label",
		NoteWrapperTemplate: "<button type='button'></button>"
	},
	ConfigBySelector: {
		"fieldset": {
			AddNoteToElementSelector: "legend",
			NoteWrapperTemplate: "<p><span style='font-weight:bolder;'>Notes are awesome!</span><span data-noteherepls></span></p>",
			PlaceNoteTextInElement: "span[data-noteherepls]"
		}
	}
});

```

#### Applying a 3rd party plugin to notes (popover)

To use another plugin alongside the note plugin you would add a function to the Initialized option and when it is called invoke your plugin.

```javascript
$.fn.fwkElementNotes("#FormContainer", {
	Initialized: function () {
		$('[data-toggle="popover"]').popover();
	},
	DefaultConfig: {
		Prepend: true,
		AddNoteToElementSelector: "label",
		NoteWrapperTemplate: "<button type='button' class='btn btn-lg btn-danger' data-toggle='popover'>Click to toggle popover</button>",
		PlaceNoteTextInAttribute: "data-content"
	}
});
```

## Options

| Name | Type | Notes |
| --- | --- | --- |
|     Initialized | *(function)* | Called when the plugin has finished creating the note elements. |
| NoteElementDataAttribute | *(selector)* | The data attribute name used to locate elements to append notes to, default is fwknote (data-fwknote). This is one way to support multiple styles of note (error vs info) by calling the plugin twice with two different selectors (say fwkerror and fwkinfo). |
|    DefaultConfig | *(json)* | This is used to provide the default rendering behavior for any matched element. See below for full options |
| ConfigBySelector | *(json)* | A json object with one or more properties in the form of "selector" : config object (see below for options. The selection criteria is top down, place the most specific selector first, if none are matched default is taken. Default options are brought over to the selector configs if not specified. Ex. { "legend p[data-employmentsection]": {options}, "legend": {options}, "label": {options} } |

#### DefaultConfig/Selector Config

| Name | Type | Notes |
| --- | --- | --- |
|     Prepend | *(bool)* | Whether or not the note is appended or prepended to its container. Default is false (append). |
| AddNoteToElementSelector | *(selector)* | By default the note element is added to the container the data-fwknote attribute is found on, often though this is a top-level container of some kind as in the dynamic form engine. To select a child element within the matched parent to place the note content in you can use this selector (so label[data-fieldlabel] or something). |
|    NoteWrapperTemplate | *(string)* | Use this to define your own html to use for the note element, by default the note content will be placed in the root element. |
| PlaceNoteTextInElement | *(selector)* | A selector that defines which child in the note wrapper template the note content should be placed in. Mutually exclusive of PlaceNoteTextInAttribute. |
|    PlaceNoteTextInAttribute | *(string)* | If you want the content of the note to be placed in an attribute instead use this property to specify which attribute to use, for instance data-content if you're creating a popover. Mutually exclusive of PlaceNoteTextInElement. |