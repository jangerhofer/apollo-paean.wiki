# Example Integration
Here is a stripped down example of the structure of a hypothetical [WordPress JSON API](http://v2.wp-api.org/) Paean library and how it interfaces with Apollo Server.

## `apollo-paean-wordpress-example` files

##### 1. Schema : `wpSchema.js`
Define the fields associated with a single Post.
```
export const wpSchema = `
type Post {
	id : Int
	title : String
	author : String
	link : String
}
`
```

##### 2. Queries : `wpQueries.js`
Define what queries can be run against the types in this library.  Here we will only be able to query a single post, using the post `id` as a selector.  This definition will be fed into the Root Query later on.
```
export const wordpressQueries = `
  wpPost(id : Int!) : post
`
```

##### 3. and 4. Root and Type Resolvers : `wpResolvers.js`
Define the root- and type-resolvers for this schema.  Notice that in the first file, all the return values are scalars.  As a result, we don't need any type resolvers.  Only in the `Queries` file is there a non-scalar return value: `post`.  We need a resolver for that data!
There is a bit of Apollo magic at play in the `wpPost` resolver below -- when we tell Apollo Server where to find our connectors, it automatically passes those connectors to our resolvers, even though we don't explicitly import the connectors.
```
export const wpTypeResolvers =  {

}

export const wpRootResolvers = {
  wpPost(_, args, context) {
    return context.connectors.wordpress.post(args.id)
  }
}
```

##### 5. Connectors : `wpConnectors.js`
Our schema is set, but our resolvers call a non-existent function when they look to load the data about a WordPress post.  Let's write that function! We're going to use a WordPress wrapper that knows what endpoint to hit to find a post with a certain `id` -- don't worry about the details of the wrapper, just know that the wrapper is going to hand us back data that conforms to our schema for a Post.
```
export default class wordpressConnectors {
    
    // The constructor can cherry-pick values from the Apollo Server context (see below).  Here we use that to
    // configure where the wrapper makes its request (whatever URL the WordPress site is hosted on).  This 
    // cherry-picking is handy because it means the developer using this library doesn't have to modify the 
    // library to specify what URL to use.
    
    constructor({wpRoot}) {
      // Create a new instance of the wrapper using the cherry-picked endpoint
      this.wp = new WP({endpoint : wpRoot})
    }

    post(id) {
    return this.wp.posts().id(id).then(function(post) {
        // Do some formatting to make the return post look like our schema for a post, then...
        return post
      })
    }
}
```

##### `index.js`
Finally, we use single index file to tie everything up with a bow.
```
import wpSchema from './wpSchema'
import wpQueries from './wpQueries'
import { wpTypeResolvers, wpRootResolvers } from './wpResolvers'
import wpConnectors from './wpConnectors'


export {wpSchema, wpQueries, wpResolvers, wpRootResolvers, wpConnectors}
```

## Apollo Server Initialization
OK, phew.  That was a lot to process.  We're on the home stretch now.  I promise.  If you got lost in the parts above, try referencing where they come back into play below here.  Hopefully, everything flying about will make some sense.  If not, feel free to open an issue and pose your question(s)!

Here is all the Paean-specific code from the integration with Apollo Server.
##### server.js
```
// We import all those things we just exported from the library to make them available to Apollo.
import {wpSchema, wpQueries, wpResolvers, wpRootResolvers, wpConnectors} from 'apollo-paean-wordpress-example'

// We define our rootQuery type for Apollo and we use ES6 string templates to sneak the wpQueries definitions into our otherwise pre-defined schema.
const rootQuery = `
  type RootQuery {
     ${wpQueries}
  }

  schema {
    query : RootQuery
  }
  `
// Our query type is `RootQuery`, the default of `combineResolvers` so we don't need a third argument.  `resolvers` winds up being a nicely-packaged conglomerate of the various resolvers we defined.
const resolvers = combineResolvers([wpRootResolvers], [wpResolvers])

// We create a connectors object to pass to Apollo.  This way, if we have multiple connectors, we can pass them all at once!
const connectors = {
    wordpress : wpConnectors
}

// Finally, `graphql-tools` sews everything up for us and we have an executable schema ready to pass to ApolloExpress or similar.
const executableSchema = makeExecutableSchema({
    typeDefs: [rootQuery, wpSchema],
    resolvers,
    connectors
});

