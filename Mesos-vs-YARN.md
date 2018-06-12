Both allow you to share resources in cluster of machines, but in what ways do they differ ?<br />

Let's see together what are the main points.


<!-- MarkdownTOC -->

- [YARN (Yet Another Resource Negociator)](#yarn)
- [Mesophere](#mesophere)

<!-- /MarkdownTOC -->

## YARN (Yet Another Resource Negociator)
- Written in **Java**
- Designed for **Hadoop** :<br />
Can safely **manage Hadoop jobs**, but is not designed for managing the entire data center
- Security : **Integrates with a security component** (Kerberos) and essentially **inherits the Hadoop security** architecture
- Rack and Machine locality : Directly handles it in your requests, which is convenient
- **Pull based** : Only handles memory scheduling (e.g. you request X containers of Y MB each)


## Mesosphere
- Written in **C++**
- Designed for **non-Hadoop** :<br />
Manages all the cluster resources
  Mesos can **manage all the resources** in your data center but not application specific scheduling
- Security : **Doesn't integrate any security component**. You need to deal with it by your own
- Rack and Machine locality : You can implement it, but it is less out of the box (you have to do it by your own)
- **Push based** : Handles memory and CPU scheduling