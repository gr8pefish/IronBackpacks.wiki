### Summary
* Address code debt
  * Fixes reoccurring bugs
  * Makes development easier
* Improve API for greater flexibility
* Increase abstraction to allow simpler porting

### Explanation

The reason for a rewrite was simply to address the growing code debt that I had incurred. There were bugs that would crop up that I would "fix" only to have them rise again; like ghosts these issues haunted me. In addition, I tried to be overly fancy in my last iteration of an "API" and pidgeon-holed myself into making future expansion very difficult. So I decided a fresh start would be best, mainly as this would simplify the backend considerably. Not only for internal use, but also to allow the creation of a true API that others could use.

As far as functionality goes, I don't expect much changes for now. However, I know that I eventually want to move into some more advanced and unique functionality (e.g. placing down backpacks in-world as TileEntities, or even just dynamically removing upgrades depending on config settings) and my old backend was too hardcoded to easily allow this. So it's essentially a case of rewriting some backend/code organization and then duplicating the pre-existing functionality to ultimately allow future expansion and easier modification overall.

This rewrite is a cost taken from the present, as an investment in future development. It is an implicit statement that this work has promise and it should continue to be developed and expanded for the benefit of all.