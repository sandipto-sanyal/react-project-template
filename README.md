# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend enabling type-aware lint rules by installing `oxlint-tsgolint` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.

# Using HTTP API using Axios
## Basic Usage
[Reference](https://www.geeksforgeeks.org/reactjs/axios-in-react-a-guide-for-beginners/)
### Get Method
```typescript
import axios from 'axios';
const App = () => {
    const [data, setData] = useState([]);
    useEffect(() => {
        axios
            .get("https://jsonplaceholder.typicode.com/posts")
            .then((response) => setData(response.data))
            .catch((err) => console.error(err));
    }, []);
    return <pre>{JSON.stringify(data, null, 2)}</pre>;
};
export default App;
```

### Post
```typescript
import axios from 'axios';

const CreatePost = () => {
    const [response, setResponse] = useState(null);
    const handlePost = () => {
        const newPost = { title: "Test Title", body: "Test Body" };

        axios
            .post("https://jsonplaceholder.typicode.com/posts", newPost)
            .then((res) => setResponse(res.data))
            .catch((err) => console.error(err));
    };

    return (
        <div>
            <button onClick={handlePost}>Send POST Request</button>
            {response && <pre>{JSON.stringify(response, null, 2)}</pre>}
        </div>
    );
};

export default CreatePost;
```

## Project API client

The app uses a preconfigured axios instance from `src/lib/http/client.ts`. Import its default export, `api`, rather than the global `axios`:

```typescript
import api from "@/src/lib/http/client";
```

The instance is configured as follows:
- `baseURL` comes from `VITE_API_BASE_URL` (see `.env`).
- `withCredentials: true`, so cookies are sent to the backend. There is no token helper; authentication relies on cookies.
- `Content-Type: application/json` is the default header.

### GET
```typescript
interface User { id: string; name: string; email: string; roles: string[]; }

const { data: users } = await api.get<User[]>("/users");
```

### POST (JSON)
```typescript
const { data: user } = await api.post<User>("/users", {
  name: "Ada",
  email: "ada@example.com",
  roles: ["admin"],
});
```

The first generic is the response type. The request body is inferred from the argument.

### DELETE and error handling
```typescript
import { isAxiosError } from "axios";

try {
  await api.delete(`/users/${id}`);
} catch (err) {
  if (isAxiosError(err) && err.response?.status === 404) {
    // handle not found
  }
}
```

### POST (FormData / multipart)
The default `Content-Type: application/json` header breaks `FormData` bodies, so clear it for that request. Leaving it unset lets the browser add `multipart/form-data` with the correct boundary.

```typescript
const form = new FormData();
form.append("userId", "42");
form.append("avatar", file);          // File from <input type="file">
form.append("caption", "Profile photo");

const { data } = await api.post<{ id: string; url: string }>("/users/avatar", form, {
  headers: { "Content-Type": undefined },
});
```
