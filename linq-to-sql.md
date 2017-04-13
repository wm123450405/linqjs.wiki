in C#
```C#
from v in table select v.id;
from v in table where v.type == 'teacher' select v.name;
```

in linq-js
```javascript
from.v.in(table).select.v.id.toArray();
from.v.in(table).where(v.type == 'teacher').select v.name.toArray();
```

use Expression