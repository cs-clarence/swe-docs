# Checks: user-docs

Verifies [authoring/documentation/user-docs](../../../authoring/documentation/user-docs.md). Tier = lowest [risk tier](../../../core/risk-tiers.md) at which to check.

| Check | Rule | Tier |
| --- | --- | --- |
| Are top-level user docs grouped by document type rather than code structure? | [group user docs by document type](../../../authoring/documentation/user-docs.md#group-user-docs-by-document-type) | Low |
| Is there a clear entry point and navigation hub for larger doc sets? | [provide a clear entry point and navigation](../../../authoring/documentation/user-docs.md#provide-a-clear-entry-point-and-navigation) | Low |
| Are user docs kept separate from developer docs? | [keep user docs separate from developer docs](../../../authoring/documentation/user-docs.md#keep-user-docs-separate-from-developer-docs) | Low |
| Is generated reference separated from hand-written docs? | [keep generated reference separate from hand-written docs](../../../authoring/documentation/user-docs.md#keep-generated-reference-separate-from-hand-written-docs) | Medium |
| Do areas link to each other instead of duplicating content? | [route between areas with links, not copies](../../../authoring/documentation/user-docs.md#route-between-areas-with-links-not-copies) | Low |
| Does the structure match the project's size without empty stubs? | [scale the structure with the project](../../../authoring/documentation/user-docs.md#scale-the-structure-with-the-project) | Low |

## Blocking

Blocking: violations of enabled *must* rules in [user-docs](../../../authoring/documentation/user-docs.md), especially generated reference that can overwrite hand-written docs or missing entry-point navigation. Classify minor layout suggestions as should fix or optional per [process](../../process.md#classify-each-finding).
