
Introducing Props.
"Props" = Properties Think of them as arguments you pass to a React component — just like function parameters.
Passing Props to a Component.
<RestaurantCard
  resName="Meghana Foods"
  cuisine="Biryani, North Indian
 />
Receiving props in the Component
const RestaurantCard = (props) => 
{ 
return( 
{props.resName}
) }

 Destructuring Props
Example,
const RestaurantCard = ({resName, cuisine}) => {
 return(
 <div>{resName}</div>
 )
}
Config Driven UI
It is a user Interface that is built and configured using a declaration configuration file or data structure, rather than being hardcoded. 
Config is the data coming from the api which keeps on changing according to different factors like user, location, etc.
Config-Driven UI" = Build your UI from a configuration object (JSON/API) instead of hardcoding components.


What is Optional Chaining?
"Check if something exists before going deeper — if not, stop and return undefined safely."

Unique Key id while using map-
Each item in the list must be uniquely identified Why?
 When we have components at same level and if a new component comes on the first without ID, DOM is going to re-render all the components again. As DOM can’t identify where to place it.
 But if we give each of them a unique ID then react knows where to put that component according to the ID. It is a good optimization and performance thing. 
Note* Never use index as keys in map. It is not recommended.
