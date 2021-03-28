In this project, we use nexus for creating our schema with a code-first approach. Code-first approach gives a better developer experience in typescript.

As read in [Project Structure)[https://github.com/Organisasjonskollegiet/voting-backend/wiki/Project-Structure] page, each package is splitted into typedefs, query, mutation and eventual subscriptions.

When defining one of these Root-types we use the corresponding rootField type. We have `queryField`, `mutationField`, `subscriptionField`. 

## RootFields vs extendType

Why should we use rootFields over extendType. extendType is cool since we can define multiple operations inside the same variable. However one such operation can quickly become very big. Therefor its easier to split each operation into each own variable. An advantage with this approach is that each operation is more readable. With rootFields each operation has less tabs, which makes it all more readable. Its also hard to mistake that a 'queryField' is for Query and so on.