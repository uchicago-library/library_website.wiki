- There is a large [[JavaScript](https://www.lib.uchicago.edu/static/base/js/jquery.track-everything.js)](https://www.lib.uchicago.edu/static/base/js/jquery.track-everything.js) that handles all this work for our main websites.
- By principle, the DOM works as source of truth
- It relies on custom definitions to be attributed via templates as HTML properties.
- In absence, it will pull deduce from the HTML context.
- There is also a function that pre-populates the HTML with a set of properties when it is too difficult to work on the templates or to deduce from context.
- Documentation on how some main screens are tracked can be seen in this [[Figma file](https://www.figma.com/design/I546YaJgcD4JR1agVR2rxD/Custom-events-documentation?node-id=0-1&t=Y11QGiBVbdz5x0ze-1)](https://www.figma.com/design/I546YaJgcD4JR1agVR2rxD/Custom-events-documentation?node-id=0-1&t=Y11QGiBVbdz5x0ze-1).

## Websites that call the script

- [[lib.uchicago.edu](http://lib.uchicago.edu/)](http://lib.uchicago.edu)
- [[catalog.lib.uchicago.edu](http://catalog.lib.uchicago.edu/)](http://catalog.lib.uchicago.edu)
- [[guides.lib.uchicago.edu](http://guides.lib.uchicago.edu/)](http://guides.lib.uchicago.edu)
- [[rooms.lib.uchicago.edu](http://rooms.lib.uchicago.edu/)](http://rooms.lib.uchicago.edu)
- [[knowledge.uchicago.edu](https://knowledge.uchicago.edu/)](https://knowledge.uchicago.edu/) (in the future, will be called via GTM, will need further customization, or another script)
- [[campub.lib.uchicago.edu](http://campub.lib.uchicago.edu/)](http://campub.lib.uchicago.edu/) (has it’s own script)
- [[researchdata.uchicago.edu](https://researchdata.uchicago.edu/)](https://researchdata.uchicago.edu/) (has it’s own script)

## New Schema September 25, 2025

- `action`
    - click (most things)
    - tab (for `role=”tab”`; and for the navbar dropdowns)
    - dropdown (`data-toggle="dropdown”`)
- `category`
    - Navigation
    - Main
    - Sidebar
    - Footer
    - Floating (Alert banners, feedback button)
    - Main Search Widget
    - Global Navbar
- `subcategory`
    - Recognizable content, function blocks, components.
    - Typically has a conceptual term like: List, Widget, Table, Form, Toolbar, Pagination
    - ex: Global Navbar, Footer, Left Sidebar, Right Sidebar, Search Widget, *** Widget, Recent News, News List, Search Results List,
    - defaults to: `.getAttribute('aria-labelledby')`, `.closest('[id]').getAttribute('id')`
- `label`
    - The actual link or button text, image alt text, or aria-label, role of the link.
    - Where links are typically highly dynamic, the role of the link will be preferred.
    - Generic: `.getAttribute('aria-label')`, `.textContent`, `.getAttribute('title')`, `.getAttribute('alt')`, 'Unknown'
    - VuFind: 'Title', 'Author', 'Holding', 'Save Record', 'Unknown'
    - Guides: 'Guide Name', 'Guide Author', 'Guide Subject', 'Guide Link', 'Guide Page Title', 'More Button', 'Unknown'
- `click_position`
    - Position of the click on a list. Typical for search results, recent news, exhibiti index, etc.
    - can be based on the index of a `<li>` item, a `<div>` as a ('.newsblock, article'), a row on a table
- `event_indecision_count`
    - Counts how many times a user has clicked on tabs or dropdowns before making a final selection.
- `event_option`
    - Adds any checkbox or radio button selected to the main link, like search options in the home page search widget.
    - Only applied to the main search widget on the homepage.

### Special Cases

- Main Search Widget, has it’s own category
- Global Navbar, has it’s own category
- Left Sidebar (typically navigation)
- Guides has a left sidebar where one part is navigation, and below is “secondary content” so Sidebar.
- Pagination? cat: Main, subcat: Pagination