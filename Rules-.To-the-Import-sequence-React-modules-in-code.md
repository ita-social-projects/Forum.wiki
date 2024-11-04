# Rules .To the Import sequence React modules in code
* Libraries (for example, React, Redux, React Router, and other npm libraries).
* empty row
* Components (start with more global components if any, then import internal components).
* empty row
* Custom hooks (if used).
* empty row
* Other resources (such as images or other specific imports).
* empty row
* CSS modules or styles (to ensure styles are applied before components that use them).
* empty row
* empty row

```sample
import { useState, useEffect } from 'react';

import axios from 'axios';

import css from './FooterAddress.module.css';


function FooterAddress() {
    const [contacts, setContacts] = useState(null);
....
```