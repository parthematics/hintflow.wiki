## Notes

### What should _hintflow_ be?
- V1, making this a React component library and make it useful. Providing everything out of the box, offering storage options to users on where they want to store global hint state, etc.
- Offering users an opinionated approach to how they want to display hints
- Also giving them an ability to override anything they want (fully configurable)

### First version features:
- Mark feels very lukewarm about the name. (he says he doesn't... but he does)
- Easy to plug and play into any React component or HTML tag
- Making sure the experience is very smooth
- > Look into potentially wrapping [FloatingUI](https://floating-ui.com/)
- Rough draft of the component API (what props, what level of control do we want to give the user)
- > How configurable / opinionated is this framework?
- What type of content should be allowed within a hint? Text + image assets, allow multi-stage hints
- Multiple hints on a page should have some concept of ordering and when to show
- > Hint delays, how long should we want before showing a hint?
- Storage backend - where are we storing the state on if a hint was dismissed?
- Documentation / playground

### Two main use cases:
- Revealing new features (product announcements)
- Showing new users how to use the platform (first-time user onboarding)