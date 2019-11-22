Create an app similar to this one https://rxviz.com/examples/basic-interval, with sidebar, left and right panel. 

Sidebar will have : 

**Getting started**
* Nesting Rules 
* Inlined Rules
* Property Values
* Traits
* Declaration
* Field rank
* Expressions
* Visibility
* Validation
* Editibility
* Property types
* Actions
* Layouts





# GETTING STARTING SECTION

Once useR clicks on THE _Getting Started_, it shows step by step tutorial. Itwill show up in the left panel. Right Panel will be used for commands, Codes samples. 

Left Panel will have two buttons **PREVIOUS | NEXT**

------------------------------------------------------------

**[Page - 1]**

## Introduction

MetaUI is driven by OSS rules (Object stylesheet), which are really similar to your css rules. They are additive where more common rules can be overriden by more specific rules. 


The easiest way to get started is to generate new angular application with `ng new` command and inside the newly created application folder run this command:

```
        ng add @ngx-metaui/rules --uiLib="material"
```

This setups and downloads all the nessesary things for you to get started. 


**[Page - 2] <NEXT>**

## App Module Imports

   Now we need to initialize MetaUI with your application. Go to your application module `src/app/app.module.ts` and add these two lines to your import section:

         @NgModule({  
          imports: [
            ..
            MetaUIRulesModule.forRoot(),
            MaterialRulesModule.forRoot()

          ]
          ..
          
        })
        export class AppModule {}

  

**[Page - 3]  <NEXT>**

 ## Create Business Object Page


Now we create simple page which we will use trhough the tutorial. 

```
        ng g c UserProfile

```

You should now have under the `src/app/user-profile` folder  new component. 

Le's launch the application to check if everythign is working. 

       
       `ng serve`



[Page - 4]  <NEXT> 

## Create domain object

      

      Domain objects usually drives User Interface and whole the business flow around it. We will use above page to display the 
      UserProfile detail.

      Let's crete an entity under `src/app/model/user.ts`.  Let's keep it simple for now.
          
            import {Entity} from '@ngx-metaui/rules';
            

            export class User implements Entity {


              constructor(
                public title?: string,                
                public firstName?: string,
                public lastName?: string,    
                public birthDate?: Date,                          
                public description?: string) {
              }

              identity(): string {
                return this.lastName;
              }


              getTypes(): any {
                return {
                  title: String,                  
                  firstName: String,                    
                  lastName: String, 
                  birthDate: Date,                 
                  description: String
                };
              }

            
              className(): string {
                return 'User';
              }

              toString(): string {
                return this.lastName;
              }
            }  

       Since javascript does not support full runtime introspection therefore we need to be able to describe our types. For this need the `getTypes()`      


```
       We are planing to improve this so you can use any javascript object but let's stick with this for now.
```
       

[Page - 5] <NEXT> 

## Create MetaUI context for UserProfile object 




To be able to generate page on they fly we need 3 thigns:

  - An object the source of our data
  - Metadata describing this object. 
     - The main source is [OSS Rules] (https://ngx-meta.github.io/rules/#/oss-rules)
     - Metadata can be also extracted directly from the object instance              
     - Metadata can be also read from our custom decorators (we will review this later).
  - We need to create an context. Context represents a stack of assignments (e.g. [object]="user", operation="create", layout="Inspect"). These values are run against the Meta rule set to compute the effective property map. The property map holds property key/value pairs that directly affects the UI (eg, component="CheckboxComponent", editable="false"). 


  Let's define our context. In the  `src/app/user-profile/user-profile.component.html` add following lines:

```html
   <h2>User Profile Page</h2>

    <m-context [object]="profile" [operation]="'operation'" layout="Inspect">
      <m-include-component></m-include-component>
    </m-context>

```

   The above creates an context with 3 assigments (object, operation and layout) to describe what is our current class, what is our current operation and desired layout and we want to include everything it generates. 

   To learn more please see [Context and Properties](https://ngx-meta.github.io/rules/#/oss-rules#context-and-properties)

[Page - 6] <NEXT>

  
 ## Prepare data

    Let's instantiate our domain object and to keep it really simple we just create new instance of our `User` classs inside the `src/app/user-profile/user-profile.component.ts`.


It should look like  this:


```ts
        import {Component OnInit} from '@angular/core';
        import {User} from '../model/user';


        @Component({
          selector: 'app-user-profile',
          templateUrl: './user-profile.component.html',
          styleUrls: ['./user-detail.component.scss']
        })
        export class UserDetailComponent implements OnInit {
          profile: User;

          ngOnInit(): void {
            
            this.profile = new User('UserProfile Fred', 'Fred', 'Flinstone', new Date(), 'Some short description');
          }
        }

```

[Page - 7]  <NEXT>

   # Test

   Now we should have almost everything we need. Let's try to run this applicaiton. As you will see it will derive the User Interface from the object only.


```
      ng serve
```

[EIGHT] <NEXT>

   ## Create OSS RULES


  To have more  control over the User Interface let's create our first OSS rule. Create file called `src/app/rules/User.oss`

  with content:

```
  class=User {
    field=title {
      label:"My Title";
    }

    field=description {
      trait:longtext;
    }
  }

  ```

  File name should always match our class name.

  We created a rule with nested selectors like we are used to the SASS, we set property `label` to custom value. We are also adding `trait property` for description. You can think of `traits` as `mixins`. Here we say "I want to display field description as text area". The trait will expand commonly defined rules for us.

  ```
    By default labels are derived automatically from the field name.
  ```

  To learn more please see [OSS Syntax](https://ngx-meta.github.io/rules/#/oss-syntax)



[Page - 8]  <NEXT>

  ## Compile rule

  Let's turn this rule into java script friendly format. As you know we cannot simply import any file and we dont want to use `require`  to import it. This compilation just turn it into a constant inside a generated file under `src/app/rules/ts/User.oss.ts`

  You can notice that compilation did other things too:
   - It automatically add export to  `src/app/rules/index.ts` file
   - This `index.ts` is export by file `user-rules.ts` which we will need in the next section. 

   We need to understand that Angular is frontend applicaiton and it cannot simply read directory content like  we would do normally in any other frameworks like node or java. 


   Run following command:

   ```
      npm run compile:oss
   ```



[Page - 9] <NEXT>   


  #Register rules

  Open up the `rc/app/app.module.ts` where we have this:


```
  export class AppModule {


      constructor(private config: MetaConfig) {
        // mandatory - you need to register user's defined rules and types since there is no
        // introspection in js

        const rules: any[] = config.get('metaui.rules.user-rules') || [];
        rules.push(userRules);
        config.set('metaui.rules.user-rules', rules);
      }
    }
```

This will register our imported `user-rules.ts` with the rule engine. There can be many registered rules in the system. Both on the library level as well as application level. 



[Page - 10]  <NEXT> 
  # Run example

  Now we shoudl have everyting in place, and let's try to run our application. 

```
   ng serve

```   

  You can see that:

    - It derives correct components for each field
    - Title field has our custom label
    - Description is text area



  Now let's try to change edit operation to `view`. Go to `src/app/user-profile/user-profile.component.html` to update it to this:

  ```
   <h2>User Profile Page</h2>

    <m-context [object]="profile" [operation]="'view'" layout="Inspect">
      <m-include-component></m-include-component>
    </m-context>
```


- You can see we have new page in read only more without any etra effort. 



  You DID it, you just rendered your first user interface using RULES. In the next chapter we will 


-=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=---
-=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=---
-=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=----=---
 

Each following section will contain panel with rules using `code mirror` [already have OSS grammer for code mirror], It might have also 1 or two tabs, one tab is OSS, another is typescript.  For each section there will be examples user can play with. 








