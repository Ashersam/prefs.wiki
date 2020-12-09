# Usage of Custom hooks and context

## Context
```
import React from 'react';
import PropTypes from 'prop-types';

import { useAuthentication } from '.';

export const AuthenticationContext = React.createContext();

export function AuthenticationContextProvider({
  config: _config,
  messages,
  authentication,
  onAuthentication,
  loadAuthentication,
  saveAuthentication,
  children,
}) {
  const {
    state, actions, component, config,
  } = useAuthentication({
    authentication, onAuthentication, config: _config, messages, loadAuthentication, saveAuthentication,
  });
  const context = {
    state,
    actions,
    component,
    config,
  };

  return (
    <AuthenticationContext.Provider value={context}>
      {children}
    </AuthenticationContext.Provider>
  );
};

```

## Custom Hooks that is used inside context
```
function useAuthentication({
  messages,
  authentication: _authentication,
  onAuthentication,
  config,
  loadAuthentication,
  saveAuthentication,
}) {
  const authentication = _authentication && deepFreeze(_authentication);

  const [error, setError] = useState();

  if (!messages) {
    messages = defaultErrorMessages;
  }

  const logout = useCallback((_auth) => {
    saveAuthentication && saveAuthentication();
  }, [saveAuthentication]);

  /*
  const update = useCallback(async (_auth) => {
    if (_auth && _auth.remember && saveAuthentication) {
      await saveAuthentication(_auth);
    }
    return onAuthentication && onAuthentication(_auth);
  }, [onAuthentication]);
*/
  const update = useCallback((_auth) => {
     
    if (onAuthentication) {
      onAuthentication(_auth);
    }
  }, [onAuthentication, saveAuthentication]);

  useEffect(() => {
    if (!authentication && loadAuthentication) {
      loadAuthentication().then(_authentication => {
        if (_authentication) {
          update(_authentication);
        }
      });
    }
  }, [authentication, loadAuthentication, update]);

  const onSubmit = useCallback(async ({
    username, password, remember,
  }) => {
    if (authentication) {
      logout();
      update();
    }
  }, [authentication, config, logout, update, onSubmitLogin]);

  const onSubmitLogin = useCallback(async ({
    username, password, remember,
  }) => {
    try {
      const authentication = await authenticate({
        username, password, config,
      });
      authentication.remember = remember;

    } catch (e) {
      console.log('Authentication error:', e);
      const friendlyError = parseError(e);

      setError(friendlyError.errorMessage);
    }
  }, [
    config, logout, update,
    messages.genericError
]);

  const component = useMemo(() => (
    config && (
      <LoginForm
        config={config}
        authentication={authentication}
        ...
      />
    )
  ), [authentication, config, error, messages.actionText, onSubmit]);

  const _config = (authentication && authentication.config) || config;

  const response = {
    state: authentication,
    actions: { update, logout, onLoginFormSubmit: onSubmit, onLoginFormSubmitLogin: onSubmitLogin },
    component,
    config: _config,
    messages: messages,
  };
  return response;
};

```

### Usage inside parent component
```
const [authentication, setAuthentication] = React.useState();

const myAuthStore = localforage.createInstance({
  driver: [localforage.INDEXEDDB],
  name: 'my-auth-store',
});


const getAuth = async () => {
  
};

const saveAuth = async (authentication) => {
  
};

const config = {
  server: "https://bg.door43.org",
  tokenid:"PlaygroundTesting",
};

const messages={
     "fdsffsdfsdfsdfsdf"
}

<AuthenticationContextProvider
  messages={messages}
  config={config}
  authentication={authentication}
  onAuthentication={setAuthentication}
  loadAuthentication={getAuth}
  saveAuthentication={saveAuth}
>
  <Component />
</AuthenticationContextProvider>
```

### Child Component
``` 
function Component() {
  const { state: authentication, actions, component } = useContext(AuthenticationContext);
};

// make use of all the states, actions and also components if any
``

