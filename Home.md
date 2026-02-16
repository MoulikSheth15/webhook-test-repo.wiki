Welcome to the webhook-test-repo wiki!
Welcome to the webhook-test-repo wiki!
[Function("GitHubWebhook")]
public async Task<HttpResponseData> Run(
    [HttpTrigger(AuthorizationLevel.Anonymous, "post")] HttpRequestData req,
    FunctionContext context)
{
    var logger = context.GetLogger("GitHubWebhook");

    string body = await new StreamReader(req.Body).ReadToEndAsync();

    logger.LogInformation("Webhook received");
    logger.LogInformation(body);

    var response = req.CreateResponse(HttpStatusCode.OK);
    await response.WriteStringAsync("Received");

    return response;
}
