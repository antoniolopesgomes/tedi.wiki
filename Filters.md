Filters
```typescript
import {Filter} from 'tedi/core';  
```
```javascript
export interface Filter<T> {
    apply(req: express.Request, res: express.Response): any;
    getDataFromRequest(req: express.Request): T;
}
```

A filter is a component that allows to modify the request or response objects before hitting the targeted controller. 
You can attach properties to the request object for later use.