There are two ways for adding support for new electronic IDs:

- **Quick and dirty**: add PKCS#11 module support with just a couple of lines, see example for Croatian eID support [here](https://github.com/web-eid/libelectronic-id/pull/2/files). However, the result will be less stable than the second option and will require installation of the eID middleware. It's a good path to start though.
- **Deliberate and sound**: add the eID card APDUs. The result will be more stable and works without the eID middleware. See example here:
  - [base class EIDIDEMIA](https://github.com/web-eid/libelectronic-id/blob/main/src/electronic-ids/pcsc/EIDIDEMIA.cpp),
  - [Estonian EstEID](https://github.com/web-eid/libelectronic-id/blob/main/src/electronic-ids/pcsc/EstEIDIDEMIA.cpp).

Please get in touch by email at help@ria.ee in case you need support with adding support for a new eID card to Web eID.