in C#
```C#
from v in table select v.id;
```

in linq-js
```javascript
Enumerable.asQueryable('tableName', sqlProvider).select(v => v.id);

Enumerable('tableName', sqlProvider).select(v => v.id);
```

use Expression