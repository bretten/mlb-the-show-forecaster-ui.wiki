In the root dir:
 - `src` - All source code
 - `tests` - All tests
 - `.env` - ENV configuration. The template is `env.example`
 - `.github` - CI/CD pipelines for Github Actions
 - `index.html` - Loads the React application from `src/main.tsx`

# src
 - `assets` - Media assets
 - `components` - Any reusable React component
   - `auth` - Authentication and authorization related components
   - `dashboard` - The main component for the administrative section that displays everything
   - `feedback` - Any component relating to giving user feedback
   - `season` - Provides (MLB) season-related functionality
   - `signalr` - Real-time messaging to the ASP.NET Core app
   - `Layout.tsx` - Displays the layout
   - `LayoutProvider.tsx` - Provider for `src/contexts/LayoutContext.ts`, for any state relating to the layout (such as `IsLoading`)
   - `NavBar.tsx` - Navigation component
 - `contexts` - React [contexts](https://react.dev/reference/react/useContext)
 - `pages` - The top-level pages in the app
 - `services` - Any non-React specific service
 - `utils` - Helper classes
 - `App.tsx` - The component for the whole app
 - `main.tsx` - The entry-point

# tests
Any component that is tested follows the same path schema as in `src`. So the tests for `src/components/auth/AuthProvider.tsx` are at `tests/components/auth/AuthProvider.test.tsx`.