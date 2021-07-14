In order to meet the specification for Access Record: HTML, Access Record: Structured and Appointment Management, you must provide the organisation in the JWT header which is reflective of the organisation or service from which the request originates. For example, you may send:

a) the physical location where the user is logged in

b) the service whom the user is working on behalf of (these may not always have static physical locations)

c) a combination of a and b where the consumer system is being developed on behalf of a shared care record or trust

