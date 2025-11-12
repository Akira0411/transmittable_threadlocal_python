# transmittable_threadlocal_python
Inspired by the Java version of Transmittable threadlocal, a Python version was implemented. It can effectively prevent parameters such as RequestId and TraceId used for tracing call chains from being explicitly passed between methods. This one has been running on Bing Ads platform since 2021.
