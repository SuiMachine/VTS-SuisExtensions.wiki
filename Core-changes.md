In order to be able to perform additional actions, the library hooks into Update of VTubeStudioAPI and replaces its entire call. It then obtains references to all static objects and caches them to avoid using reflections every VTS frame. Finally it peaks into the the inbound messages queue just like the original VTS API and performs identical actions. I then expend its switch case with additional calls that I want.

So far these are:
* ExtendedDropItemRequest