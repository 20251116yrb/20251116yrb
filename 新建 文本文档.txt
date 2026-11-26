#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <regex.h>
char * map_file(const char * file, int * psize)
{
    int fd;
    fd = open(file,O_RDWR);
    if(fd < 0)
    {
        perror("open");
        exit(EXIT_FAILURE);
    }
    int size;
    size = lseek(fd,0,SEEK_END);
    *psize = size;
    char * ptr = NULL;
    ptr = mmap(NULL,size,PROT_READ|PROT_WRITE,MAP_PRIVATE,fd,0);
    if(ptr == MAP_FAILED)
    {
        perror("mmap");
        close(fd);
        exit(EXIT_FAILURE);
    }
    close(fd);
    return ptr;
}
int main(void)
{
    char * ptr=NULL;
    int psize;
    ptr = map_file("url.txt",&psize);
    char * copy_ptr = NULL;
    copy_ptr = ptr;
    regex_t preg;
    char * regex_str = "<a[ \t]+.*href=\"([^\"]+)\".*>([^<]+)</a>";
    size_t nmatch = 3;
    regmatch_t pmatch[nmatch];
    char href[1024];
    char title[1024];
    int err;
    if((err = regcomp(&preg,regex_str,REG_EXTENDED))>0){
        char errbuf[256];
        regerror(err,&preg,errbuf,sizeof(errbuf));
        printf("regcomp error : %s\n",errbuf);
        return -1;
    }
    while((regexec(&preg,ptr,nmatch,pmatch,0))==0){
        bzero(href,sizeof(href));
        bzero(title,sizeof(title))；
        int hlen = pmatch[1].rm_eo - pmatch[1].rm_so;
        snprintf(href,hlen+1,"%s",ptr+pmatch[1].rm_so);
        int tlen = pmatch[2].rm_eo - pmatch[2].rm_so;
        snprintf(title,tlen+1,"%s",ptr+pmatch[2].rm_so);
        printf("链接地址：%s  链接标题：%s\n",href,title);
        ptr+=pmatch[0].rm_eo;
    }
    regfree(&preg);
    munmap(copy_ptr, psize);
    return 0;
}