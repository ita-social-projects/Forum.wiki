# Rules .To the Import sequence React modules in code
* Libraries (for example, React, Redux, React Router, and other npm libraries).
_* empty row_
* CSS modules or styles (to ensure styles are applied before components that use them).
_* empty row_
* Components (start with more global components if any, then import internal components).
_* empty row_
* Custom hooks (if used).
_* empty row_
* Other resources (such as images or other specific imports).
_* empty row_
_* empty row_

```sample
import { useState, useEffect } from 'react';

import axios from 'axios';

import css from './FooterAddress.module.css';


function FooterAddress() {
    const [contacts, setContacts] = useState(null);
....
```