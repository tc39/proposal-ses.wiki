# Does the subGlobal need to be part of Standard SES itself?

In order to run legacy **scripts** in SES, the Caja experience says we need to provide a relatively high fidelity emulation of a shared mutable global object. But this is only needed for legacy scripts. It is not needed for modules, even legacy modules, since a module's interaction with its apparent globals is much more principled. Non-legacy POLA libraries will abhor an emulated mutable global, so it certainly needs to be possible to run Standard SES without one.

Does the SES Standard itself need to provide any mechanism to make it possible for SES users to provide a subGlobal emulation of the global object for their scripts? Or can SES users do it for themselves without such special support?