#technical #itemization 

**`UItemDefinition`** is composed of one or more **`UItemFragment`** subobjects, held in its
**`Fragments`** array. Those authored fragments are templates, not a separate definition type.

`UItemDefinition` is used to create `UMythicItemInstance`.

When an **Item Instance** is created from an ItemDefinition, `Initialize` loops through
`ItemDef->Fragments` and calls `AddFragment` on each. `AddFragment` builds a **new object of the
same fragment class**, using the definition's fragment as the archetype — there is no separate
`FragmentInstanceClass`.

The new fragment is added to the ItemInstance's **`ItemFragments`** array (server-authoritative,
replicated), and its `OnInstanced` is called. The base implementation sets the fragment's
`ParentItemInstance` to the owning ItemInstance; subclasses override it for their own setup.

> **Names corrected 2026-08-20.** This note used to say `FragmentDefinitions`,
> `FragmentInstanceClass` and `ItemFragmentInstances`. None of those exist in the source. The shape
> of the flow was right; only the names were stale.

![](Drawings/_ItemComposition.svg)