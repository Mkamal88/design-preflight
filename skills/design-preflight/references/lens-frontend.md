# Lens: frontend

Run this when the spec changes a screen, a form, navigation or client state. Bundle size and rendering cost are in `lens-latency.md`.

1. **Reuse.** Is there already a component, hook, API client or design token for this? Name it. A second dialog, table or date helper needs a reason.
2. **Where state lives.** One owner for each piece of state: server data in the project's data layer, shareable state (filters, tabs, page) in the URL, the rest local. Look for copies that can drift apart, and for a cache that is not refreshed after a write.
3. **Every state of the screen.** Loading, empty, error, partial, no permission, and very long or very many items. Can the user retry after an error, and is their input kept?
4. **Request lifecycle.**
   - An old response arriving after a newer one (typing in a search box, switching tabs): cancel it, or ignore it by request ID.
   - A component that unmounts during a request: what is cancelled, and what must carry on at the server?
   - Double clicks and resubmits: disable the control, and make the server safe to call twice.
   - Timers, listeners, streams and polls that are not cleaned up.
5. **Leaving the page.** Unsaved changes, work in progress, the back button, refresh, a second tab, an expired session. What is lost, what is resumed, and what does the user see on return? In-app navigation and closing the tab need separate handling.
6. **Forms.** Client checks match the server's rules. Server errors appear next to their field. Focus moves to the first error.
7. **Accessibility.** Keyboard use, visible focus, labels, focus inside dialogs and back to the trigger, status changes announced, contrast, and no meaning carried by colour alone.
8. **Responsive.** The smallest supported width, touch targets, long words, the on-screen keyboard, wide tables.
9. **Languages.** Text comes from the project's translation files, with no sentences built from pieces. Plurals, dates and numbers follow the locale. Allow for longer text and right-to-left if the project supports it.
10. **Trust.** Hiding a button is not a permission check: confirm the server refuses too. No secrets in the bundle. User content is not rendered as raw HTML.

**Evidence.** Trace one real path through the code: user action → handler → request → state change → what is shown. For a timing problem, write the order of events that breaks it.

*Example: the user leaves while a report is being built. The component unmounts and drops the response, the server carries on, and on return the screen starts a second build.*
