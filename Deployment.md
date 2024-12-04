Since the backend app simply loads the static files as an SPA, the `CD` pipeline needs only to provide these build artifacts.

The workflow is as follows:
1. A [release](https://github.com/bretten/mlb-the-show-forecaster-ui/releases) is created in the [UI repo](https://github.com/bretten/mlb-the-show-forecaster-ui) whenever it is ready to deploy
2. The [CD pipeline](https://github.com/bretten/mlb-the-show-forecaster-ui/blob/main/.github/workflows/cd.yml) is triggered by the release and stores the build files on the release page
3. When the backend app is being deployed, it builds a Docker image that includes that latest static React files (or a tag of choosing)
4. The Docker container is deployed and runs the ASP.NET Core app, which in turn loads the React static files