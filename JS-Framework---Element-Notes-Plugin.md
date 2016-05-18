# Dynamic Form Validation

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
I'm working on it. This would be way easier if I had done this from the start, now I have to work my sample backwards to get these docs!

