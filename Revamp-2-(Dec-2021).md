(Revamp around first 2 weeks of December 2021)

## Design Decision: Changing styling library from react bootstrap to material UI

**Rationale #1:**
React bootstrap uses some deprecated code that causes the components not to show up properly in Jumpal

**Rationale #2:**
React bootstrap has limited color customization functionality which makes it hard to differentiate the components from each other. This would impact the user experience and make it harder for them to figure out how to use Jumpal hence we decided to make the switch.

## Fix some async bug with fetching users
Some bug with usage of firebase authentication was causing some jank in the loading of the pages. This problem also caused the behaviour of the site to be rather indeterministic. This problem was fixed in this revamp.

## Add spinners to allow pages to load before trying to render data
![spinner demo](https://user-images.githubusercontent.com/65641198/168568156-00dec583-993e-422b-af7c-a0a807ed0d42.gif)

I wrapped some components into spinners to make sure not to render the component with incomplete data.

## Result of UI revamp
![ui revamp result demo](https://user-images.githubusercontent.com/65641198/168570295-4e25360e-d346-49b7-8d45-db9a55c8b1fc.gif)


## Reflections after revamp
Areas for improvement:
- UI State management (aka view models) (can use React features such as passing components as props or React Context to manage state better)
- Be more mindful of re-rendering
- Do more caching (of static assets and also server caching and browser caching)
- Use rest API to abstract out interactions with firebase realtime database to increase code quality and scalability.
