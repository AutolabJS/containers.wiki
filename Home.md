To create a shortcut to an existing docker image, see this [stackoverflow](https://stackoverflow.com/questions/25310770/clone-docker-image-to-dockerhub-account) answer. Use this technique to create alias for Gitlab and MySQL containers. Remember to tag specific image ID instead of the tag. That way we are sure of the image we are pulling.

To test the containers, use[dgoss](https://github.com/aelsabbahy/goss/tree/master/extras/dgoss) + [goss](https://github.com/aelsabbahy/goss), [goole's way](https://opensource.googleblog.com/2018/01/container-structure-tests-unit-tests.html) using [container structure tests](https://github.com/GoogleContainerTools/container-structure-test).


A tangential thought: [bazel](https://bazel.build/) or [waf](waf.io) seem interesting for running user code on the execution nodes.


Instructions to push the docker images: [docker push](https://docs.docker.com/docker-cloud/builds/push-images/)