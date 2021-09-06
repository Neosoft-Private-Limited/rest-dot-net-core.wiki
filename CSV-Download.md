
### Description
Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.

### NuGet Packages

We need to install **CsvHelper** package from NuGet Package Manager.


### Code Snippet

Create an interface named _ICsvExporter_ at location Core/ProjectName.Application/Contracts/Infrastructure as below,

```bash
 public interface ICsvExporter
    {
        byte[] ExportEventsToCsv(List<EventExportDto> eventExportDtos);
    }
```

Create a service class named _CsvExporter_ at location Core/Infrastructure/ProjectName.Infrastructure/FileExport  to implement _ICsvExporter_ interface,

```bash
public class CsvExporter : ICsvExporter
    {
        public byte[] ExportEventsToCsv(List<EventExportDto> eventExportDtos)
        {
            using var memoryStream = new MemoryStream();
            using (var streamWriter = new StreamWriter(memoryStream))
            {
                using var csvWriter = new CsvWriter(streamWriter);
                csvWriter.WriteRecords(eventExportDtos);
            }

            return memoryStream.ToArray();
        }
    }
```

Configure this in _InfrastructureServiceRegistration_ at same location as below,

```bash
public static class InfrastructureServiceRegistration
    {
        public static IServiceCollection AddInfrastructureServices(this IServiceCollection services, IConfiguration configuration)
        {
            services.AddTransient<ICsvExporter, CsvExporter>();
            return services;
        }
    }
```

Then, create a event handler named _CreateEventCommandHandler_ at location Core/ProjectName.Application/Features/Events/Queries/GetEventsExport,

```bash
public class GetEventsExportQueryHandler : IRequestHandler<GetEventsExportQuery, EventExportFileVm>
    {
        private readonly IAsyncRepository<Event> _eventRepository;
        private readonly IMapper _mapper;
        private readonly ICsvExporter _csvExporter;

        public GetEventsExportQueryHandler(IMapper mapper, IAsyncRepository<Event> eventRepository, ICsvExporter csvExporter)
        {
            _mapper = mapper;
            _eventRepository = eventRepository;
            _csvExporter = csvExporter;
        }

        public async Task<EventExportFileVm> Handle(GetEventsExportQuery request, CancellationToken cancellationToken)
        {
            var allEvents = _mapper.Map<List<EventExportDto>>((await _eventRepository.ListAllAsync()).OrderBy(x => x.Date));

            var fileData = _csvExporter.ExportEventsToCsv(allEvents);

            var eventExportFileDto = new EventExportFileVm() { ContentType = "text/csv", Data = fileData, EventExportFileName = $"{Guid.NewGuid()}.csv" };

            return eventExportFileDto;
        }
    }
```


### Demo

Demo video to get the clear result view of above implemented module.

[![CSV Download](https://user-images.githubusercontent.com/80381121/131616548-6fc8b784-3e04-436d-aab2-0d7865186904.png)](https://user-images.githubusercontent.com/80381121/131328602-469b420f-c4f0-43a2-8ba1-b5fba4d4f9bd.mp4)


### Reference Links 
***