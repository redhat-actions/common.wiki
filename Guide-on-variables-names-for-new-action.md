# Variable names for new action

While creating a new action, it will be nice if we maintain consistency in naming variables across the org.

This will not only help developers in choosing name of the variables, but will also help users of the action to understand the use of variables and will avoid confusion of different variable names doing the same task.

## Openshift Related Variables:

<table>
  <thead>
    <tr>
      <th>Variable name</th>
      <th>Description</th>
    </tr>
  </thead>

  <tr>
    <td>oc_version</td>
    <td>
      oc version to install. It can be a version (eg. 4.6.0) or a URL pointing to an oc download. If left blank, the latest oc is installed.
    </td>
  </tr>

  <tr>
    <td>openshift_server_url</td>
    <td>
      The Openshift server URL.
    </td>
  </tr>

  <tr>
    <td>openshift_token</td>
    <td>The Openshift bearer token.</td>
  </tr>

  <tr>
    <td>openshift_username</td>
    <td>The Openshift username. Must be used with openshift_password. </td>
  </tr>

  <tr>
    <td>openshift_password</td>
    <td>The Openshift password. Must be used with openshift_username. </td>
  </tr>

  <tr>
    <td>insecure_skip_tls_verify</td>
    <td>Skip TLS certificate verification when connecting to the cluster. </td>
  </tr>

  <tr>
    <td>certificate_authority_data</td>
    <td>Contents of a Certificate Authority (.crt) file for your cluster's SSL certificate. </td>
  </tr>

  <tr>
    <td>skip_kubeconfig</td>
    <td>Do not generate kubeconfig or export its path. </td>
  </tr>

  <tr>
    <td>namespace</td>
    <td>Set current context's namespace to this, after logging in. </td>
  </tr>
</table>

## Image build related variables:

<table>
  <thead>
    <tr>
      <th>Variable name</th>
      <th>Description</th>
    </tr>
  </thead>

  <tr>
    <td>image</td>
    <td>
     The name (reference) of the image to build.
    </td>
  </tr>

  <tr>
    <td>tag</td>
    <td>
      The tag of the image to build.
    </td>
  </tr>

  <tr>
    <td>base-image</td>
    <td>The base image to use to create a new container image. </td>
  </tr>

  <tr>
    <td>dockerfiles</td>
    <td>The list of Dockerfile paths (eg: ./Dockerfile). </td>
  </tr>

  <tr>
    <td>context</td>
    <td>The path of the directory to use as context (default: .). </td>
  </tr>

  <tr>
    <td>content</td>
    <td>The list of files/directories to copy inside the base image. </td>
  </tr>

  <tr>
    <td>entrypoint</td>
    <td>The entry point to set for containers based on image. </td>
  </tr>

  <tr>
    <td>port</td>
    <td>The port to expose when running containers based on image. </td>
  </tr>

  <tr>
    <td>workdir</td>
    <td>The working directory to use within the container. </td>
  </tr>

  <tr>
    <td>envs</td>
    <td>The list of environment variables to be set when running containers based on image. </td>
  </tr>

  <tr>
    <td>build-args</td>
    <td>The List of --build-args to pass to buildah. </td>
  </tr>

  <tr>
    <td>oci</td>
    <td>Set to true to build using the OCI image format instead of the Docker image format.</td>
  </tr>
</table>


## Image Registry Related Variables:

<table>
  <thead>
    <tr>
      <th>Variable name</th>
      <th>Description</th>
    </tr>
  </thead>

  <tr>
    <td>image</td>
    <td>
    The name of the image to push.
    </td>
  </tr>

  <tr>
    <td>tag</td>
    <td>
      The tag of the image to push.
    </td>
  </tr>

  <tr>
    <td>registry</td>
    <td>The registry where to push the image (eg. quay.io/username). </td>
  </tr>

  <tr>
    <td>username</td>
    <td>The username to use as credential to authenticate to the registry. </td>
  </tr>

  <tr>
    <td>password</td>
    <td>The password to use as credential to authenticate to the registry. </td>
  </tr>

  <tr>
    <td>tls-verify</td>
    <td>Verify TLS certificates when contacting the registry. </td>
  </tr>

  <tr>
    <td>registry-path</td>
    <td>The registry path to which the image was pushed. </td>
  </tr>
</table>
