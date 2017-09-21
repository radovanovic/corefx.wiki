Things to check if they need to go upstream:

1. pkg krb5 is needed for build (it provides gssapi/gssapi_ext.h)
2. cd Tools/dotnetcli/shared/Microsoft.NETCore.App/2.0.0-preview1-002111-00/ && ln -s /usr/local/lib/libunwind.so.8