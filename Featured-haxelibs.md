### Goals

We want to give high-quality haxelibs more visibility and encourage community members to work together instead of causing fragmentation. The idea is that if we support a given haxelib, it becomes the go-to solution for what it does and users are less likely to start their own projects just because they would approach things differently.

### Approach

We allow users to apply their libraries for receiving a "featured" label. Selected curators then check the submission for a set of requirements (see below) and accept or refuse them. At some point we are going to provide a "batteries included" option on the Haxe installers to automatically install all featured libraries.

### Library Requirements

We have to define a list of what is required for a library to be featured. This list is then published properly for transparency. Some items might be:

* properly documented: Both API documentation and some notion of tutorials if applicable.
* unit tested: We prefer a framework that reports code coverage (e.g. mcover) but don't insist on it.
* well maintained: Ideally the library has more than one maintainer, but we would be fine with a single person as long as we can be sure they are committed to it.
* useful: This is a bit of an elastic clause, but we don't want to include something which has really obscure use-cases which likely only very few people are going to need.
* not redundant: This is the anti-fragmentation clause. We don't want to have two libraries which have very similar goals.

### Potential problems

* In some cases, especially at the beginning, we are going to have to pick one library over another. This might annoy some people and we have to be really careful with that and communicate it properly.

### Concrete TODO:

* Reserve the "featured" tag for haxelib.
* Select curators.
* Properly write and publish the requirements.
* Announce the idea.