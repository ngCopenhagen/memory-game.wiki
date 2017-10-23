## ngCopenhagen
### Angular Workshop for Beginners

## Create your first component 
```bash
ng g component gameboard --inline-template
```
## Show gameboard component
Change the html in src/app/app.component.html to:
```html
<itu-gameboard></itu-gameboard>
```
## Change the text of the gameboard component
To change the text in the gameboard component go to src/app/gameboard/gameboard.component.ts

## Refactor the gameboard component to use an external template
Please notice that using external templates are default using the Angular-CLI. 
Therefore by not using "--inline-template" your component will be generated with an external template and style
```typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'itu-gameboard',
  templateUrl: './gameboard.component.html',
  styleUrls: ['./gameboard.component.css']
})
export class GameboardComponent implements OnInit {
  constructor() { }
  ngOnInit() {
  }
}
```