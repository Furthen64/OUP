# Overview

OUP stands for OPC, UA, PLC and houses the big three.


# genesis discussions
"This repo comes from one that has an MIT license, so 
you can create a new repo like OUP from its source 
if you keep the required MIT copyright/license notice. "

> See LICENSE.md

You may also relicense your own new code under MIT, but you cannot remove attribution from copied Microsoft/OPC Foundation-derived code.

Important caveats:

    Keep LICENSE.md or equivalent MIT notices for copied code.
    Remove/replace Microsoft branding, package IDs, repository URLs, product names, icons, Docker image names, etc.
    Review bundled assets/files such as OPC UA NodeSet XML/.uanodes, companion spec files, samples, and generated content separately.
    Dependencies are not all “your MIT code”; they retain their own licenses.
    The repo currently references OPCFoundation.NetStandard.Opc.Ua.Core packages, and the current OPC Foundation .NET Standard stack is MIT licensed, but verify the exact package/version license before publishing.
    “OPC UA” may involve trademark/specification terms separate from source-code licensing.

 you can make a clean MIT-based OUP repo, especially if you base it on the current MIT OPC UA Core situation, but the safest route is to copy only the parts you need, preserve notices, remove branding, and document that OPC Foundation packages are external MIT dependencies. 