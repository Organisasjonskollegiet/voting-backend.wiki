In this project, we use nexus for creating our schema with a code-first approach. Code-first approach gives a better developer experience in typescript.

As read in [Project Structure)[https://github.com/Organisasjonskollegiet/voting-backend/wiki/Project-Structure] page, each package is splitted into typedefs, query, mutation and eventual subscriptions.

## RootFields vs extendType
When defining one of these Root-types we use the corresponding `rootField` type, such as `queryField`, `mutationField`, `subscriptionField`. 

This project has chosen to use `rootTypes` as its standard. The advantage of `extendType` is that we can define multiple operations in one `definition(t)`. However one such definintion can quickly become very big. Therefor its easier to split each operation into each own variable. An advantage with this approach is that each operation is more readable. With `rootFields` each operation has less tabs, which makes it all more readable. It's also hard to mistake which `rootType` is in usage.