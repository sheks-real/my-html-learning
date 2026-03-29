# type - 01                             
  
1. Home (portfolio + hero) 
2. Blog
3. Projects / Dashboard
4. Contact (forms)
5. Accessibility Statement

## Page 1: HOME
**This page proves:**
- Semantic HTML
- Accessibility
- Proper structure
- Clean hierarchy
### Sections to include (in order):
1. Skip Link
2. Header (branding + navigation)
3. Hero (intro)
4. About (who you are)
5. Skills (summary, not flashy)
6. Featured Content (links to Blog / Projects)
7. Footer (contact + copyright)

### Pseudocode
``` DOCUMENT
 ├── skip link (keyboard users)
 ├── header
 │    ├── site title
 │    └── navigation
 ├── main
 │    ├── hero section
 │    ├── about section
 │    ├── skills section
 │    └── featured links section
 └── footer
      ├── contact info
      └── accessibility note
 ```

 ### To Notice

- No ARIA unless needed
- Every section has a heading
- Landmarks are clean and minimal
- Navigation is simple and readable
- This page already passes accessibility audits

*use ctrl + shift + v* to preview readme.md

## Page 2: BLOG
**this page proves:**
- article vs section
- time
- figure + figcaption
- aside (author / metadata)
- Accessible reading order
- SEO + screen reader friendliness

### Pseudocode
```DOCUMENT
 ├── skip link
 ├── header
 │    └── navigation
 ├── main
 │    ├── page title
 │    ├── article (post 1)
 │    │    ├── header (title + time)
 │    │    ├── figure (image)
 │    │    └── content
 │    ├── article (post 2)
 │    └── aside (about author)
 └── footer
```

## Page 3: PROJECT
**this page proves:**
- article for projects
- Media (images, video)
- Accessible tables
- Clear content grouping
- Dashboard-style layout

```DOCUMENT
 ├── skip link
 ├── header + nav
 ├── main
 │    ├── page intro
 │    ├── section: projects
 │    │    ├── article (project 1)
 │    │    └── article (project 2)
 │    ├── section: dashboard summary
 │    │    └── accessible table
 └── footer
 ```

## Page 4: CONTACT
**this page proves:**
- form semantics
- label correctness
- fieldset + legend
- Required fields
- Error/help text
- Keyboard + screen reader flow 
``` DOCUMENT
 ├── skip link
 ├── header + nav
 ├── main
 │    ├── intro
 │    └── form
 │         ├── fieldset (contact info)
 │         ├── fieldset (message)
 │         └── submit
 └── footer
```
## Page 5: ACCESSIBILITY
**this page proves:**
- Professional awareness
- WCAG understanding
- Honest limitations
- Contact path for accessibility issues
```DOCUMENT
 ├── skip link
 ├── header + nav
 ├── main
 │    ├── intro
 │    ├── standards
 │    ├── supported features
 │    ├── known limitations
 │    └── contact info
 └── footer
 ```