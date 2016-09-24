# Current Roadmap Priorities #

### Stage X - Basics ###
- syntax: continue to clean up and settle core functionality syntax to a diverse but concise set
- syntax: after some conversations, I realize that many like having a keyword for functions, to accommodate those with that need, the _optional_ `fn` keyword will be _re-introduced_. The general syntax for function def will be _exactly the same_, only, the keyword _may_ be prefixed. Personally preferred visualization is after all a strong motive of Onyx.
- syntax: improve and nail down rules for multi-line expressions, line continuation
- syntax: nail down `end`-token handling. Several differently elaborate forms has passed, atm it is in a limbo state. (`end some-fun-name`, `end SomeType` optional explicitness variations)
- tooling: stylizer (#93)
   - Suitable _basic set_ of _configurability_ of style
   - Note: Crystal's own formatter seem to have gone in a direction that is highly suitable for re-use. Great news.
   - The goal is _"complete" freedom_ of individual visualization of code while having an official styling for public repo, and thus commits and merges. Several ideas for logistics in the filesystem are being pondered.
      - It must work well for sublime, atom, vim, emacs, your-favourite, etc, and of course without hassles in regards to git.
- syntax: Complete the user defined literal suffixes (#76)
- syntax+semantics: Anonymous types (may be slightly more complex than initially considered) (#49)
- syntax+semantics: _possibly_ _limited form_ of "non hygienic" "literal macros" (similar to the hideous C/C++ pre-compiler) for specific purposes. Unless they can be solved another way.
- syntax+semantics: ensure cross language Onyx-Crystal macros + templates works as intended (much more tests needed) (#53)
- semantics: "reverse inference" of literal numbers to match the type of lvalue or params (_when_ exact restriction or type declaration exist) (not issed yet) - this must probably be accepted in crystal core to be fully viable.
- semantics+syntax: automatic resolution of unqualified enum-constants in args and ivar assigns (when exact restriction or type declaration exist) (#52)
- Nail naming of std-types (#45)
- Decide on names of type-reasoning constructs (#74)
- Decide on possible deviations of naming of stdlib de-facto methods (#74)
- DOCS! (not issued)
- More samples (#54)
- tooling: Web-based "play with onyx" and "style explorer" (related to #4)
- syntax: Unicode alternatives to ASCII-symbols / matching groupers (requires extensive testing for best choices with best support in _most fonts, editors, platforms_ with most consistent look possible) (#69)
- syntax: Weed out decidedly unwanted redundant alternatives (for ex. case/when/switch/branch/cond, etc.) (related to #13)

### Stage Y ###
- syntax+semantics+stdlib: Parallelism model (#79)
- _Maybe_, at this stage: Fast precise GC (not issued - "secret" side project ;-) )
   - May be ditched entirely if it doesn't work out (novel untried design)
   - depends on the official parallelism model of the language runtime to be ready
- syntax+semantics: versatile match-construct with destructuring (not issued yet)
- syntax+semantics: `my-fun() -> 'please-dont-override` (closest thing to `'final` for Onyx), with `'redef`, etc. as complement for monkey patching/inheritance safe guarding (_might postpone_) (not issued yet?)
- syntax+semantics: immut/mut symbols checking (_might postpone_) (not issued yet?)
- syntax+semantics: function purity declaration and validation (_might postpone_) (not issued yet?)
- clean up and refactor code base! (not issued yet)

### Stage Z ###
- Static compilation / ensuring a way of compiling "no-deps" binaries. (#80)
- Release Onyx 1.0 alpha

### Stage U - Post 1.0 ###
- syntax+semantics: better optimization and verification, escape analysis, etc. (not issued yet)
- reporting: continue to improve error analysis and messages, reducing boring effort and debugging time of the coder
- syntax+semantics: possibly "code modes" concept (not issued yet)
