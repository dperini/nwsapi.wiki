What follows is a list of CSS selectors currently supported in latest NWSAPI version.

The list has been built upon current "W3C Selectors Level 3":http://www.w3.org/TR/css3-selectors/, but differs in that it contains some deprecated specification that we needed to temporarily maintain.

Text and/or character selectors (content) have no meanings for applications, they don't work on element nodes but on text nodes, which do not provide an event interface.

h3. Universal selector

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. &#42; (asterisk) | any Element |

h3. Tag, Id and Class selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E | an Element of type E |
|{ width: 80px }. E#fooId | an E element with ID equal to "fooId" |
|{ width: 80px }. E.fooClass | an E element with CLASS equal to "fooClass" |

h3. Combinators selectors (child and siblings)

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E F | an F element descendant child of an E element |
|{ width: 80px }. E > F | an F element direct child of an E element |
|{ width: 80px }. E + F | an F element immediately preceded by an E element |
|{ width: 80px }. E ~ F | an F element preceded by an E element |

h3. Attribute selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E[foo] | an E element with a "foo" attribute |
|{ width: 80px }. E[foo="bar"] | an E element whose "foo" attribute value is exactly equal to "bar" |
|{ width: 80px }. E[foo^="bar"] | an E element whose "foo" attribute value begins exactly with the string "bar" |
|{ width: 80px }. E[foo$="bar"] | an E element whose "foo" attribute value ends exactly with the string "bar" |
|{ width: 80px }. E[foo*="bar"] | an E element whose "foo" attribute value contains the substring "bar" |
|{ width: 80px }. E[foo~="bar"] | an E element whose "foo" attribute value is a list of whitespace-separated values, one of which is exactly equal to "bar" |
|{ width: 80px }. E[foo&#124;="en"] | an E element whose "foo" attribute value is a hyphen-separated list of values beginning (from the left) with "en" |

h3. Structural pseudo-classes selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 128px }. E:root | an E element, root of the document |
|{ width: 128px }. E:empty | an E element that has no children (including text nodes) |
|{ width: 128px }. E:nth-child(n) | an E element, the n-th child of its parent |
|{ width: 128px }. E:nth-of-type(n) | an E element, the n-th sibling of its type |
|{ width: 128px }. E:nth-last-child(n) | an E element, the n-th child of its parent, counting from the last one |
|{ width: 128px }. E:nth-last-of-type(n) | an E element, the n-th sibling of its type, counting from the last one |
|{ width: 128px }. E:first-child | an E element, first child of its parent |
|{ width: 128px }. E:last-child | an E element, last child of its parent |
|{ width: 128px }. E:only-child | an E element, only child of its parent |
|{ width: 128px }. E:first-of-type | an E element, first sibling of its type |
|{ width: 128px }. E:last-of-type | an E element, last sibling of its type |
|{ width: 128px }. E:only-of-type | an E element, only sibling of its type |

h3. Negation pseudo-classes selector

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E:not(s) | an E element that does not match simple selector s |

h3. Hyper-link, Target and Language pseudo-classes selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E:link | an E element being the source anchor of an hyper-link never visited |
|{ width: 80px }. E:visited | an E element being the source anchor of an hyper-link already visited |
|{ width: 80px }. E:target | an E element being the target of the referring URI |
|{ width: 80px }. E:lang(it) | an E element having content in language "it" |

h3. User action pseudo-classes selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E:active | an E element during certain user actions |
|{ width: 80px }. E:hover | an E element during a mouse over action |
|{ width: 80px }. E:focus | an E element being the focus of the document |

h3. UI element state pseudo-classes selectors

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E:enabled | an UI element E whose "disabled" property is set to false |
|{ width: 80px }. E:disabled | an UI element E whose "disabled" property is set to true |
|{ width: 80px }. E:checked | an UI element E whose "checked" or "selected" property is set to true ~(radio, checkbox, option)~ |

h3. WebForms and HTML5 support (optional external add-on)

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E:indeterminate | an UI element E whose "indeterminate" property is set to true |
|{ width: 80px }. E:default | an UI element E whose "defaultChecked" or "defaultSelected" properties are set to true |
|{ width: 80px }. E:optional | an UI element E whose "required" property is set to false |
|{ width: 80px }. E:required | an UI element E whose "required" property is set to true |
|{ width: 80px }. E:invalid | an UI element E with constraint validation that do not satisfy its constraints |
|{ width: 80px }. E:valid | an UI element E with constraint validation that satisfy its constraints |
|{ width: 80px }. E:in-range | an UI element E with constraint validation not suffering for overflow or underflow |
|{ width: 80px }. E:out-of-range | an UI element E with constraint validation suffering for overflow or underflow |
|{ width: 80px }. E:read-only | an UI element E whose "readOnly" property is set to true |
|{ width: 80px }. E:read-write | an UI element E whose "readOnly" property is set to false |

h3. Legacy support (optional external add-on)

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E[foo!="bar"] | an E element whose "foo" attribute value is not exactly equal to "bar" |
|{ width: 80px }. E:selected | an UI element E whose "selected" property is set to true (option) |
|{ width: 80px }. E:contains() | an E element whose textual contents contain the given substring |

h3. Content pseudo-element selectors (not supported)

table{ border: 1px solid black; width: 100% }.
|{ width: 80px }. E::after | generated content after an E element |
|{ width: 80px }. E::before | generated content before an E element |
|{ width: 80px }. E::selection | portion of a document highlighted by the user |
|{ width: 80px }. E::first-line | the first formatted line of an E element |
|{ width: 80px }. E::first-letter | the first formatted letter of an E element |
