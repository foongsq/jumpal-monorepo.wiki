Timeline: 2 weeks in Feb 2022 and 1 week in May 2022
## Purpose
This revamp was focused on improving code quality, readability and reusability of components. I also completed revamping the UI of profile and freestyle pages, which was leftover work from the second revamp.

## Leftover UI revamp:
### Freestyle pages
<img width="400" alt="image" src="https://user-images.githubusercontent.com/65641198/168234444-9aff7c47-3fbe-47d4-9a13-afe66d0a7434.png">

### Profile page
<img width="400" alt="image" src="https://user-images.githubusercontent.com/65641198/168547811-cb63de2d-9e4a-4da5-a550-ce7b62eed922.png">

## Set up automatic linter using ESLint to enforce code quality

I set up automatic linting (lints on each save) for javascript to ensure that the code written adheres to conventional coding standards. 

## Added new shared UI components
### JumpalSpinnerWrapper

Wraps code into a wrapper which renders a spinner if `loading` variable is set to true and renders children otherwise.

Original code to achieve such functionality: 

```
if (loading) {
  return <Spinner />;
} else {
  return <div>...</div>;
}
```

New code (using JumpalSpinnerWrapper):

This way, we can reduce levels of nesting and also keep the jsx code shorter and cleaner.
```
<JumpalSpinnerWrapper loading={loading}>
  <div> ... </div>
</JumpalSpinnerWrapper>
```

### JumpalPossiblyEmpty

Wraps code into a wrapper which displays children if `isPopulated` variable is true and displays a message otherwise.

Original code to achieve such functionality: 

```
if (isPopulated) {
  return <div>...</div>;
} else {
  return <p>No personal best record, add new record above.</p>
}
```

New code (using JumpalPossiblyEmpty):

This way, we can reduce levels of nesting and also keep the jsx code shorter and cleaner.
```
<JumpalPossiblyEmpty
  isPopulated={isDataPopulated(data)}
  msg="No personal best record, add new record above."
>
  <div> ... </div>
</JumpalPossiblyEmpty>
```

## Abstracted Firebase interactions into hooks
Previously, all the Firebase interactions was done within the frontend components itself, leading to components that violate the Single Responsibility Principle. This also resulted in high coupling, and made it hard to update the code.

I have now abstracted these functions and logic into custom hooks such as `usePbDb` which manages interactions with personal best records in the database, and `useAuth` which manages user authentication.

### Use of useContext to prevent prop drilling of callbacks

Created a context wrapper to store all the functions from the hook so that it can be accessed from different components in different hierarchy levels. This is because for firebase to update properly, we can only use 1 instance of the hook. Hence to prevent having to pass down callbacks many levels, we can set up a context to allow children components to access the functions directly.

```
const SkillsApi = createContext(null);

function SkillList() {
  const [sl, loading, getSl, getSkill, addSkill, delSkill, updateSkill] = useSlDb();

  const api = { getSl, getSkill, addSkill, delSkill, updateSkill };

  return (
    <SkillsApi.Provider value={api}>
      ...
    </SkillsApi.Provider>
  );
}

function SkillCollapsible(props) {
  const api = useContext(SkillsApi);

  const handleDelete = async () => {
    await api.delSkill(id);
  };
  ...
}
```

## Abstracted messages into `constants.js`

Originally, error messages and feedback messages were interspersed throughout the codebase, making it hard to standardize them. Now, they are all contained within a single file. Since we can view them all at a glance, we can standardize and edit them easily.

```
export const messages = {
  PB_NOT_SIGNED_IN: 'Please sign in to see your personal bests.',
  SD_NOT_SIGNED_IN: 'Please sign in to see your speed data.',
  SKILL_NOT_SIGNED_IN: 'Please sign in to see your freestyle skills.',
  IG_NOT_SIGNED_IN: 'Please sign in to see your Instagram inspiration.',
  NOTLEARNT_SKILLS_EMPTY: 'No skills to learn... Add some above!',
  LEARNT_SKILLS_EMPTY: 'Have not learnt any skills, jiayou!',
  SD_EMPTY: 'Nothing to display, start by entering a new speed record above.',
  PB_EMPTY: 'Nothing to display, start by entering a new personal best above.',
  SKILLS_EMPTY: 'Nothing to display, start by adding some skills above.',
  IG_EMPTY: 'Nothing to display, start by adding some posts above.',
};
```

## Abstracted utility functions into `utils.js`

In the beginning, I did not abstract these functions out of the react components, since the functions are only being used by one component. However, these functions started to clutter up the components, making the code less readable. Hence I decided to abstract them out.

## Clean up imports
I consolidated exports from the shared UI components into 1 `index.js` file, and exported them together. This makes it such that I don't have to import each component individually from each file, and can simply import them all at once.

index.js

```
import JumpalAlertFeedback, { alertSeverity } from './JumpalAlertFeedback';
import JumpalButton from './JumpalButton';
import JumpalErrorText from './JumpalErrorText';
import JumpalPossiblyEmpty from './JumpalPossiblyEmpty';
import JumpalSpinnerWrapper from './JumpalSpinnerWrapper';
import JumpalToggleButtons from './JumpalToggleButtons';

export {
  JumpalAlertFeedback,
  alertSeverity,
  JumpalButton,
  JumpalErrorText,
  JumpalPossiblyEmpty,
  JumpalSpinnerWrapper,
  JumpalToggleButtons,
};
```

## useJumpalToast() hook

In Jumpal, Toasts were used in sending feedback to users about statuses of actions (i.e deletion success, error during edit). However, I found that inserting these Toasts manually into the DOM cluttered up the DOM and the state of the components, even after I tried abstracting out as much logic as I could. Hence I decided to render the Toasts outside of the DOM by using [React Portals](https://reactjs.org/docs/portals.html) to create a portal to render the Toast on a separate DOM. I also created a `useJumpalToast` hook to make the Toast as easy to trigger as possible.

**Original code to render Toasts (aka. Alerts):**
```
function NewSkillModal() {
  const [success, setSuccess] = useState(null);
  const [warn, setWarn] = useState(null);
  const [error, setError] = useState(null);
...
  const submitEntry = async (event) => {
    if (!isValid) {
      setError('Invalid skill name, please try again.');
      ...
    }
    if (success) {
      setSuccess('New skill saved successfully!');
    }
  };

 return (
    <div>
      <JumpalAlertFeedback
        msg={success}
        severity={alertSeverity.SUCCESS}
        onClose={() => setSuccess(null)}
        global
      />
      <JumpalAlertFeedback
        msg={warn}
        severity={alertSeverity.WARN}
        onClose={() => setWarn(null)}
        global
      />
      <JumpalAlertFeedback
        msg={error}
        severity={alertSeverity.ERROR}
        onClose={() => setError(null)}
      />
      ...
}
``` 

**New code to render Toasts:**
```
function NewSkillModal() {
  const Toast = useJumpalToast();

  const submitEntry = async (event) => {
    if (!isValid) {
      Toast.error('Invalid skill name, please try again.');
      ...
    }
    if (success) {
      Toast.success('New skill saved successfully!');
    }
  };
  ...
}
```
[Reference](https://medium.com/@aibolkussain/creating-toast-api-with-react-hooks-94e454379632)

## useJumpalConfirm() hook

Similar to the `useJumpalToast()` hook, I abstracted out the confirmation dialog modals into a hook which exposes a `confirm` api that renders a confirmation dialog across the screen. This is done so that the confirmation modals don't have to be inserted into the DOM of custom React elements. This is also to make it easier for us to integrate it with the API calls made.

Sample usage of the hook:
```
  const handleDelete = async () => {
    confirm({
      title: 'Confirm deletion',
      msg: 'Are you sure you want to delete this skill?',
      onConfirm: async () => {
        const res = await api.delSkill(id);
        Toast.apiFeedback({ res, successMsg: messages.SKILL_DEL_SUCCESS });
      },
    });
  };
```